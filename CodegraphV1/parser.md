# Parser Reference

SwiftSyntax CLI that extracts structured JSON from Swift source files.

## Package.swift

```swift
// swift-tools-version:5.9
import PackageDescription

let package = Package(
    name: "CodeGraphParser",
    platforms: [.macOS(.v13)],
    dependencies: [
        .package(url: "https://github.com/apple/swift-syntax.git", from: "509.0.0")
    ],
    targets: [
        .executableTarget(
            name: "codegraph-parser",
            dependencies: [
                .product(name: "SwiftSyntax", package: "swift-syntax"),
                .product(name: "SwiftParser", package: "swift-syntax")
            ]
        )
    ]
)
```

## Main Parser

```swift
import Foundation
import SwiftSyntax
import SwiftParser

struct CodeEntity: Codable {
    let id: String
    let type: String
    let name: String
    let file: String
    let line: Int
    let column: Int
    let parent: String?
    let signature: String?
    let body: String?
    let attributes: [String]
    let modifiers: [String]
    let inheritedTypes: [String]
}

struct Relationship: Codable {
    let from: String
    let to: String
    let type: String
    let file: String
    let line: Int
}

struct ParseResult: Codable {
    let entities: [CodeEntity]
    let relationships: [Relationship]
}

final class CodeGraphVisitor: SyntaxVisitor {
    var entities: [CodeEntity] = []
    var relationships: [Relationship] = []
    
    private let filePath: String
    private let sourceFile: SourceFileSyntax
    private var parentStack: [String] = []
    
    init(filePath: String, sourceFile: SourceFileSyntax) {
        self.filePath = filePath
        self.sourceFile = sourceFile
        super.init(viewMode: .sourceAccurate)
    }
    
    private func makeID(_ name: String) -> String {
        let parent = parentStack.last ?? ""
        return parent.isEmpty ? name : "\(parent).\(name)"
    }
    
    private func location(of node: some SyntaxProtocol) -> (line: Int, column: Int) {
        let loc = node.startLocation(converter: SourceLocationConverter(fileName: filePath, tree: sourceFile))
        return (loc.line, loc.column)
    }
    
    override func visit(_ node: ClassDeclSyntax) -> SyntaxVisitorContinueKind {
        let name = node.name.text
        let id = makeID(name)
        let loc = location(of: node)
        
        entities.append(CodeEntity(
            id: id, type: "class", name: name, file: filePath,
            line: loc.line, column: loc.column, parent: parentStack.last,
            signature: nil, body: nil,
            attributes: node.attributes.map { $0.trimmedDescription },
            modifiers: node.modifiers.map { $0.trimmedDescription },
            inheritedTypes: node.inheritanceClause?.inheritedTypes.map { $0.type.trimmedDescription } ?? []
        ))
        
        for inherited in node.inheritanceClause?.inheritedTypes ?? [] {
            relationships.append(Relationship(from: id, to: inherited.type.trimmedDescription, type: "inherits", file: filePath, line: loc.line))
        }
        
        if let parent = parentStack.last {
            relationships.append(Relationship(from: parent, to: id, type: "contains", file: filePath, line: loc.line))
        }
        
        parentStack.append(id)
        return .visitChildren
    }
    
    override func visitPost(_ node: ClassDeclSyntax) { parentStack.removeLast() }
    
    override func visit(_ node: StructDeclSyntax) -> SyntaxVisitorContinueKind {
        let name = node.name.text
        let id = makeID(name)
        let loc = location(of: node)
        
        entities.append(CodeEntity(
            id: id, type: "struct", name: name, file: filePath,
            line: loc.line, column: loc.column, parent: parentStack.last,
            signature: nil, body: nil,
            attributes: node.attributes.map { $0.trimmedDescription },
            modifiers: node.modifiers.map { $0.trimmedDescription },
            inheritedTypes: node.inheritanceClause?.inheritedTypes.map { $0.type.trimmedDescription } ?? []
        ))
        
        for inherited in node.inheritanceClause?.inheritedTypes ?? [] {
            relationships.append(Relationship(from: id, to: inherited.type.trimmedDescription, type: "conforms_to", file: filePath, line: loc.line))
        }
        
        if let parent = parentStack.last {
            relationships.append(Relationship(from: parent, to: id, type: "contains", file: filePath, line: loc.line))
        }
        
        parentStack.append(id)
        return .visitChildren
    }
    
    override func visitPost(_ node: StructDeclSyntax) { parentStack.removeLast() }
    
    override func visit(_ node: FunctionDeclSyntax) -> SyntaxVisitorContinueKind {
        let name = node.name.text
        let id = makeID(name)
        let loc = location(of: node)
        
        var sig = "func \(name)"
        if let generics = node.genericParameterClause { sig += generics.trimmedDescription }
        sig += node.signature.trimmedDescription
        
        entities.append(CodeEntity(
            id: id, type: "function", name: name, file: filePath,
            line: loc.line, column: loc.column, parent: parentStack.last,
            signature: sig, body: node.body?.statements.trimmedDescription,
            attributes: node.attributes.map { $0.trimmedDescription },
            modifiers: node.modifiers.map { $0.trimmedDescription },
            inheritedTypes: []
        ))
        
        if let parent = parentStack.last {
            relationships.append(Relationship(from: parent, to: id, type: "contains", file: filePath, line: loc.line))
        }
        
        // Extract function calls
        if let body = node.body {
            let callVisitor = FunctionCallVisitor(callerID: id, filePath: filePath, sourceFile: sourceFile)
            callVisitor.walk(body)
            relationships.append(contentsOf: callVisitor.calls)
        }
        
        return .skipChildren
    }
    
    override func visit(_ node: ProtocolDeclSyntax) -> SyntaxVisitorContinueKind {
        let name = node.name.text
        let id = makeID(name)
        let loc = location(of: node)
        
        entities.append(CodeEntity(
            id: id, type: "protocol", name: name, file: filePath,
            line: loc.line, column: loc.column, parent: parentStack.last,
            signature: nil, body: nil,
            attributes: node.attributes.map { $0.trimmedDescription },
            modifiers: node.modifiers.map { $0.trimmedDescription },
            inheritedTypes: node.inheritanceClause?.inheritedTypes.map { $0.type.trimmedDescription } ?? []
        ))
        
        parentStack.append(id)
        return .visitChildren
    }
    
    override func visitPost(_ node: ProtocolDeclSyntax) { parentStack.removeLast() }
    
    override func visit(_ node: ExtensionDeclSyntax) -> SyntaxVisitorContinueKind {
        let extendedType = node.extendedType.trimmedDescription
        let id = "extension_\(extendedType)_\(entities.count)"
        let loc = location(of: node)
        
        entities.append(CodeEntity(
            id: id, type: "extension", name: extendedType, file: filePath,
            line: loc.line, column: loc.column, parent: nil,
            signature: nil, body: nil,
            attributes: node.attributes.map { $0.trimmedDescription },
            modifiers: node.modifiers.map { $0.trimmedDescription },
            inheritedTypes: node.inheritanceClause?.inheritedTypes.map { $0.type.trimmedDescription } ?? []
        ))
        
        relationships.append(Relationship(from: id, to: extendedType, type: "extends", file: filePath, line: loc.line))
        
        parentStack.append(id)
        return .visitChildren
    }
    
    override func visitPost(_ node: ExtensionDeclSyntax) { parentStack.removeLast() }
}

final class FunctionCallVisitor: SyntaxVisitor {
    var calls: [Relationship] = []
    private let callerID: String
    private let filePath: String
    private let sourceFile: SourceFileSyntax
    
    init(callerID: String, filePath: String, sourceFile: SourceFileSyntax) {
        self.callerID = callerID
        self.filePath = filePath
        self.sourceFile = sourceFile
        super.init(viewMode: .sourceAccurate)
    }
    
    override func visit(_ node: FunctionCallExprSyntax) -> SyntaxVisitorContinueKind {
        let calledName = extractCalledName(node.calledExpression)
        if !calledName.isEmpty {
            let loc = node.startLocation(converter: SourceLocationConverter(fileName: filePath, tree: sourceFile))
            calls.append(Relationship(from: callerID, to: calledName, type: "calls", file: filePath, line: loc.line))
        }
        return .visitChildren
    }
    
    private func extractCalledName(_ expr: ExprSyntax) -> String {
        if let identifier = expr.as(DeclReferenceExprSyntax.self) {
            return identifier.baseName.text
        }
        if let memberAccess = expr.as(MemberAccessExprSyntax.self) {
            let member = memberAccess.declName.baseName.text
            if let base = memberAccess.base {
                let baseName = extractCalledName(base)
                return baseName.isEmpty ? member : "\(baseName).\(member)"
            }
            return member
        }
        return ""
    }
}

// Entry point
let args = CommandLine.arguments
guard args.count >= 2 else {
    fputs("Usage: codegraph-parser <path>\n", stderr)
    exit(1)
}

func parseFile(_ path: String) throws -> ParseResult {
    let source = try String(contentsOfFile: path)
    let sourceFile = Parser.parse(source: source)
    let visitor = CodeGraphVisitor(filePath: path, sourceFile: sourceFile)
    visitor.walk(sourceFile)
    return ParseResult(entities: visitor.entities, relationships: visitor.relationships)
}

func parseDirectory(_ path: String) throws -> ParseResult {
    var all = ParseResult(entities: [], relationships: [])
    let fm = FileManager.default
    let enumerator = fm.enumerator(atPath: path)!
    
    while let file = enumerator.nextObject() as? String {
        guard file.hasSuffix(".swift"),
              !file.contains(".build"), !file.contains("DerivedData") else { continue }
        let fullPath = (path as NSString).appendingPathComponent(file)
        let result = try parseFile(fullPath)
        all = ParseResult(
            entities: all.entities + result.entities,
            relationships: all.relationships + result.relationships
        )
    }
    return all
}

do {
    var isDir: ObjCBool = false
    guard FileManager.default.fileExists(atPath: args[1], isDirectory: &isDir) else {
        fputs("Path not found: \(args[1])\n", stderr)
        exit(1)
    }
    
    let result = isDir.boolValue ? try parseDirectory(args[1]) : try parseFile(args[1])
    let encoder = JSONEncoder()
    encoder.outputFormatting = [.prettyPrinted, .sortedKeys]
    print(String(data: try encoder.encode(result), encoding: .utf8)!)
} catch {
    fputs("Error: \(error)\n", stderr)
    exit(1)
}
```

## Python Consumer

```python
import subprocess
import json
from pathlib import Path
from dataclasses import dataclass

@dataclass
class CodeEntity:
    id: str
    type: str
    name: str
    file: str
    line: int
    parent: str | None
    signature: str | None
    body: str | None

@dataclass
class Relationship:
    from_id: str
    to_id: str
    type: str
    file: str
    line: int

def parse_swift_project(path: Path) -> tuple[list[CodeEntity], list[Relationship]]:
    parser = Path(__file__).parent / "swift_parser/.build/release/codegraph-parser"
    result = subprocess.run([str(parser), str(path)], capture_output=True, text=True)
    if result.returncode != 0:
        raise RuntimeError(f"Parser failed: {result.stderr}")
    
    data = json.loads(result.stdout)
    entities = [CodeEntity(e["id"], e["type"], e["name"], e["file"], e["line"], 
                           e.get("parent"), e.get("signature"), e.get("body")) 
                for e in data["entities"]]
    relationships = [Relationship(r["from"], r["to"], r["type"], r["file"], r["line"]) 
                     for r in data["relationships"]]
    return entities, relationships
```
