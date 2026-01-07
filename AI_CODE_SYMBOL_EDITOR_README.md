# AI Code Symbol Editor

A guide to building an AI system that parses code into symbols and provides a controlled interface for symbol-level editing. The AI can only manipulate code through structured symbol operations, never raw text writes.

## Table of Contents

- [Concept Overview](#concept-overview)
- [Architecture](#architecture)
- [Symbol Access Control](#symbol-access-control)
- [Implementation Guide](#implementation-guide)
  - [Step 1: Parse Code into Symbols](#step-1-parse-code-into-symbols)
  - [Step 2: Build the Symbol Registry](#step-2-build-the-symbol-registry)
  - [Step 3: Apply Access Control](#step-3-apply-access-control)
  - [Step 4: Create AI Tool Interface](#step-4-create-ai-tool-interface)
  - [Step 5: Execute Symbol Operations](#step-5-execute-symbol-operations)
- [Config File Specification](#config-file-specification)
- [Complete Example](#complete-example)
- [Advanced Patterns](#advanced-patterns)

---

## Concept Overview

Traditional AI code assistants write code as raw text, which creates several problems:

1. **Uncontrolled scope** - AI can modify any part of the codebase
2. **Syntax errors** - Raw text generation can produce invalid code
3. **Context loss** - AI doesn't understand the semantic structure
4. **Security risks** - No way to restrict what the AI can touch

**Symbol-level editing** solves these problems by:

1. Parsing code into semantic symbols (functions, classes, methods, etc.)
2. Exposing only structured operations (replace function body, rename parameter, etc.)
3. Applying access control per-symbol (invisible, readonly, editable)
4. Regenerating valid code from the modified AST

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Source Code   │────▶│   AST Parser     │────▶│  Symbol Tree    │
│   (text file)   │     │   (tree-sitter)  │     │  (structured)   │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                          │
                                                          ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Updated Code   │◀────│ Code Generator   │◀────│   AI Editor     │
│   (text file)   │     │   (from AST)     │     │  (tools only)   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

---

## Architecture

### Core Components

```
┌────────────────────────────────────────────────────────────────────┐
│                        AI Code Symbol Editor                        │
├─────────────────┬──────────────────┬──────────────────────────────┤
│                 │                  │                              │
│  Symbol Parser  │  Access Control  │  AI Tool Interface           │
│                 │                  │                              │
│  • tree-sitter  │  • Config loader │  • listSymbols()             │
│  • code-chunk   │  • Permission    │  • getSymbol(name)           │
│  • AST queries  │    resolver      │  • replaceSymbolBody(...)    │
│                 │  • Visibility    │  • renameSymbol(...)         │
│                 │    filter        │  • addSymbol(...)            │
│                 │                  │  • deleteSymbol(...)         │
└────────┬────────┴────────┬─────────┴──────────────┬───────────────┘
         │                 │                        │
         ▼                 ▼                        ▼
┌─────────────────┐ ┌──────────────────┐  ┌─────────────────────────┐
│  Symbol         │ │  .symbol-access  │  │  LLM (Claude, GPT, etc) │
│  Registry       │ │  config file     │  │                         │
│                 │ │                  │  │  Receives: visible      │
│  Map<name, {    │ │  yaml/json with  │  │  symbols only           │
│    type,        │ │  per-symbol      │  │                         │
│    signature,   │ │  access levels   │  │  Can only: use provided │
│    body,        │ │                  │  │  tool operations        │
│    location     │ │                  │  │                         │
│  }>             │ │                  │  │                         │
└─────────────────┘ └──────────────────┘  └─────────────────────────┘
```

---

## Symbol Access Control

### Access Levels

| Level | Description | AI Can See | AI Can Modify |
|-------|-------------|------------|---------------|
| `invisible` | Symbol is hidden from AI | No | No |
| `readonly` | AI can see but not modify | Yes | No |
| `editable` | AI can see and modify | Yes | Yes |

### Use Cases

- **`invisible`**: Security-sensitive code, credentials handling, internal implementation details
- **`readonly`**: Public APIs, type definitions, contracts the AI should understand but not change
- **`editable`**: Implementation code the AI is allowed to modify

---

## Implementation Guide

### Step 1: Parse Code into Symbols

Use the `code-chunk` library to parse source code into semantic symbols:

```typescript
import { chunk, createChunker } from 'code-chunk'
import Parser from 'web-tree-sitter'

// Types for our symbol system
interface CodeSymbol {
  name: string
  type: 'function' | 'method' | 'class' | 'interface' | 'type' | 'enum'
  signature: string
  body: string
  docstring: string | null
  parent: string | null
  byteRange: { start: number; end: number }
  lineRange: { start: number; end: number }
  children: CodeSymbol[]
}

// Parse a file into symbols
async function parseFileToSymbols(
  filepath: string,
  code: string
): Promise<CodeSymbol[]> {
  const chunks = await chunk(filepath, code, {
    maxChunkSize: 50000, // Large to get complete entities
    contextMode: 'full',
  })

  const symbols: CodeSymbol[] = []

  for (const c of chunks) {
    for (const entity of c.context.entities) {
      symbols.push({
        name: entity.name,
        type: entity.type as CodeSymbol['type'],
        signature: entity.signature ?? entity.name,
        body: extractBody(code, c.byteRange),
        docstring: entity.docstring ?? null,
        parent: c.context.scope[0]?.name ?? null,
        byteRange: c.byteRange,
        lineRange: entity.lineRange ?? c.lineRange,
        children: [],
      })
    }
  }

  return buildSymbolTree(symbols)
}

function extractBody(code: string, range: { start: number; end: number }): string {
  return code.slice(range.start, range.end)
}

function buildSymbolTree(symbols: CodeSymbol[]): CodeSymbol[] {
  // Organize symbols into parent-child relationships
  const rootSymbols: CodeSymbol[] = []
  const symbolMap = new Map<string, CodeSymbol>()

  for (const symbol of symbols) {
    symbolMap.set(symbol.name, symbol)
  }

  for (const symbol of symbols) {
    if (symbol.parent && symbolMap.has(symbol.parent)) {
      symbolMap.get(symbol.parent)!.children.push(symbol)
    } else {
      rootSymbols.push(symbol)
    }
  }

  return rootSymbols
}
```

### Step 2: Build the Symbol Registry

Create a registry that maintains the symbol index and handles lookups:

```typescript
interface SymbolRegistry {
  symbols: Map<string, CodeSymbol>
  byType: Map<CodeSymbol['type'], CodeSymbol[]>
  byParent: Map<string | null, CodeSymbol[]>
  sourceCode: string
  filepath: string
}

function createSymbolRegistry(
  filepath: string,
  code: string,
  symbols: CodeSymbol[]
): SymbolRegistry {
  const registry: SymbolRegistry = {
    symbols: new Map(),
    byType: new Map(),
    byParent: new Map(),
    sourceCode: code,
    filepath,
  }

  function indexSymbol(symbol: CodeSymbol) {
    // Index by name (use qualified name for nested symbols)
    const qualifiedName = symbol.parent
      ? `${symbol.parent}.${symbol.name}`
      : symbol.name
    registry.symbols.set(qualifiedName, symbol)

    // Index by type
    if (!registry.byType.has(symbol.type)) {
      registry.byType.set(symbol.type, [])
    }
    registry.byType.get(symbol.type)!.push(symbol)

    // Index by parent
    if (!registry.byParent.has(symbol.parent)) {
      registry.byParent.set(symbol.parent, [])
    }
    registry.byParent.get(symbol.parent)!.push(symbol)

    // Recursively index children
    for (const child of symbol.children) {
      indexSymbol(child)
    }
  }

  for (const symbol of symbols) {
    indexSymbol(symbol)
  }

  return registry
}
```

### Step 3: Apply Access Control

Load access control configuration and filter symbols:

```typescript
type AccessLevel = 'invisible' | 'readonly' | 'editable'

interface SymbolAccessConfig {
  // Default access level for all symbols
  default: AccessLevel

  // Override access by symbol type
  byType?: Partial<Record<CodeSymbol['type'], AccessLevel>>

  // Override access by specific symbol name (supports glob patterns)
  byName?: Record<string, AccessLevel>

  // Override access by parent symbol
  byParent?: Record<string, AccessLevel>
}

interface AccessControlledSymbol extends CodeSymbol {
  access: AccessLevel
}

function applyAccessControl(
  registry: SymbolRegistry,
  config: SymbolAccessConfig
): Map<string, AccessControlledSymbol> {
  const controlled = new Map<string, AccessControlledSymbol>()

  for (const [name, symbol] of registry.symbols) {
    const access = resolveAccessLevel(name, symbol, config)

    // Skip invisible symbols entirely
    if (access === 'invisible') {
      continue
    }

    controlled.set(name, {
      ...symbol,
      access,
      // Redact body for invisible children
      children: symbol.children.filter(child => {
        const childAccess = resolveAccessLevel(
          `${name}.${child.name}`,
          child,
          config
        )
        return childAccess !== 'invisible'
      }),
    })
  }

  return controlled
}

function resolveAccessLevel(
  qualifiedName: string,
  symbol: CodeSymbol,
  config: SymbolAccessConfig
): AccessLevel {
  // Priority: byName > byParent > byType > default

  // Check specific name overrides (with glob support)
  for (const [pattern, access] of Object.entries(config.byName ?? {})) {
    if (matchesPattern(qualifiedName, pattern)) {
      return access
    }
  }

  // Check parent overrides
  if (symbol.parent && config.byParent?.[symbol.parent]) {
    return config.byParent[symbol.parent]
  }

  // Check type overrides
  if (config.byType?.[symbol.type]) {
    return config.byType[symbol.type]!
  }

  // Return default
  return config.default
}

function matchesPattern(name: string, pattern: string): boolean {
  // Simple glob matching: * matches any characters
  const regex = new RegExp(
    '^' + pattern.replace(/\*/g, '.*').replace(/\?/g, '.') + '$'
  )
  return regex.test(name)
}
```

### Step 4: Create AI Tool Interface

Define the tools the AI can use to interact with symbols:

```typescript
interface AISymbolTools {
  // Read operations (always allowed for visible symbols)
  listSymbols(): VisibleSymbol[]
  getSymbol(name: string): VisibleSymbol | null
  searchSymbols(query: string): VisibleSymbol[]

  // Write operations (only for editable symbols)
  replaceSymbolBody(name: string, newBody: string): OperationResult
  renameSymbol(name: string, newName: string): OperationResult
  addParameter(functionName: string, param: ParameterDef): OperationResult
  removeParameter(functionName: string, paramName: string): OperationResult
  addSymbol(parentName: string | null, symbol: NewSymbolDef): OperationResult
  deleteSymbol(name: string): OperationResult
}

// What the AI sees (body redacted based on context)
interface VisibleSymbol {
  name: string
  qualifiedName: string
  type: CodeSymbol['type']
  signature: string
  docstring: string | null
  access: 'readonly' | 'editable'
  parent: string | null
  children: string[] // Just names, not full symbols
}

interface OperationResult {
  success: boolean
  error?: string
  updatedCode?: string
}

interface ParameterDef {
  name: string
  type: string
  defaultValue?: string
}

interface NewSymbolDef {
  name: string
  type: CodeSymbol['type']
  signature: string
  body: string
  docstring?: string
}

function createAITools(
  registry: SymbolRegistry,
  controlledSymbols: Map<string, AccessControlledSymbol>
): AISymbolTools {
  return {
    listSymbols(): VisibleSymbol[] {
      return Array.from(controlledSymbols.values()).map(toVisibleSymbol)
    },

    getSymbol(name: string): VisibleSymbol | null {
      const symbol = controlledSymbols.get(name)
      return symbol ? toVisibleSymbol(symbol) : null
    },

    searchSymbols(query: string): VisibleSymbol[] {
      const results: VisibleSymbol[] = []
      for (const symbol of controlledSymbols.values()) {
        if (
          symbol.name.toLowerCase().includes(query.toLowerCase()) ||
          symbol.signature.toLowerCase().includes(query.toLowerCase()) ||
          symbol.docstring?.toLowerCase().includes(query.toLowerCase())
        ) {
          results.push(toVisibleSymbol(symbol))
        }
      }
      return results
    },

    replaceSymbolBody(name: string, newBody: string): OperationResult {
      const symbol = controlledSymbols.get(name)

      if (!symbol) {
        return { success: false, error: `Symbol '${name}' not found` }
      }

      if (symbol.access !== 'editable') {
        return {
          success: false,
          error: `Symbol '${name}' is readonly and cannot be modified`
        }
      }

      // Validate the new body (parse it to check syntax)
      const validation = validateSymbolBody(symbol.type, newBody)
      if (!validation.valid) {
        return { success: false, error: validation.error }
      }

      // Apply the change to source code
      const updatedCode = replaceRange(
        registry.sourceCode,
        symbol.byteRange,
        reconstructSymbol(symbol, newBody)
      )

      return { success: true, updatedCode }
    },

    renameSymbol(name: string, newName: string): OperationResult {
      const symbol = controlledSymbols.get(name)

      if (!symbol) {
        return { success: false, error: `Symbol '${name}' not found` }
      }

      if (symbol.access !== 'editable') {
        return {
          success: false,
          error: `Symbol '${name}' is readonly and cannot be renamed`
        }
      }

      // Validate new name
      if (!isValidIdentifier(newName)) {
        return { success: false, error: `'${newName}' is not a valid identifier` }
      }

      // Find and replace all references (simplified - real impl would use scope analysis)
      const updatedCode = renameSymbolInCode(
        registry.sourceCode,
        symbol,
        newName
      )

      return { success: true, updatedCode }
    },

    addParameter(functionName: string, param: ParameterDef): OperationResult {
      const symbol = controlledSymbols.get(functionName)

      if (!symbol) {
        return { success: false, error: `Function '${functionName}' not found` }
      }

      if (symbol.type !== 'function' && symbol.type !== 'method') {
        return { success: false, error: `'${functionName}' is not a function` }
      }

      if (symbol.access !== 'editable') {
        return { success: false, error: `Function '${functionName}' is readonly` }
      }

      const updatedCode = addParameterToFunction(
        registry.sourceCode,
        symbol,
        param
      )

      return { success: true, updatedCode }
    },

    removeParameter(functionName: string, paramName: string): OperationResult {
      // Similar implementation...
      return { success: false, error: 'Not implemented' }
    },

    addSymbol(parentName: string | null, def: NewSymbolDef): OperationResult {
      // Validate parent exists and is editable (if specified)
      if (parentName) {
        const parent = controlledSymbols.get(parentName)
        if (!parent) {
          return { success: false, error: `Parent '${parentName}' not found` }
        }
        if (parent.access !== 'editable') {
          return { success: false, error: `Cannot add to readonly parent` }
        }
      }

      // Generate code for new symbol
      const newCode = generateSymbolCode(def)

      // Insert at appropriate location
      const updatedCode = insertSymbol(
        registry.sourceCode,
        parentName ? controlledSymbols.get(parentName)! : null,
        newCode
      )

      return { success: true, updatedCode }
    },

    deleteSymbol(name: string): OperationResult {
      const symbol = controlledSymbols.get(name)

      if (!symbol) {
        return { success: false, error: `Symbol '${name}' not found` }
      }

      if (symbol.access !== 'editable') {
        return { success: false, error: `Symbol '${name}' is readonly` }
      }

      const updatedCode = deleteRange(registry.sourceCode, symbol.byteRange)

      return { success: true, updatedCode }
    },
  }
}

function toVisibleSymbol(symbol: AccessControlledSymbol): VisibleSymbol {
  return {
    name: symbol.name,
    qualifiedName: symbol.parent ? `${symbol.parent}.${symbol.name}` : symbol.name,
    type: symbol.type,
    signature: symbol.signature,
    docstring: symbol.docstring,
    access: symbol.access,
    parent: symbol.parent,
    children: symbol.children.map(c => c.name),
  }
}
```

### Step 5: Execute Symbol Operations

Create the code modification engine:

```typescript
function replaceRange(
  code: string,
  range: { start: number; end: number },
  replacement: string
): string {
  return code.slice(0, range.start) + replacement + code.slice(range.end)
}

function deleteRange(
  code: string,
  range: { start: number; end: number }
): string {
  // Also remove trailing newline if present
  let end = range.end
  if (code[end] === '\n') end++
  return code.slice(0, range.start) + code.slice(end)
}

function reconstructSymbol(symbol: CodeSymbol, newBody: string): string {
  // Reconstruct the full symbol with its signature and new body
  switch (symbol.type) {
    case 'function':
    case 'method':
      return `${symbol.signature} {\n${indentBody(newBody)}\n}`
    case 'class':
      return `${symbol.signature} {\n${indentBody(newBody)}\n}`
    default:
      return newBody
  }
}

function indentBody(body: string, spaces: number = 2): string {
  const indent = ' '.repeat(spaces)
  return body
    .split('\n')
    .map(line => indent + line)
    .join('\n')
}

function validateSymbolBody(
  type: CodeSymbol['type'],
  body: string
): { valid: boolean; error?: string } {
  // Use tree-sitter to validate the body is syntactically correct
  // This prevents the AI from generating invalid code
  try {
    // Wrap body in appropriate context for parsing
    const wrappedCode = wrapForValidation(type, body)
    // Parse with tree-sitter and check for errors
    // ... parsing logic ...
    return { valid: true }
  } catch (e) {
    return { valid: false, error: `Invalid syntax: ${e}` }
  }
}

function wrapForValidation(type: CodeSymbol['type'], body: string): string {
  switch (type) {
    case 'function':
      return `function __validate__() { ${body} }`
    case 'method':
      return `class __Validate__ { __validate__() { ${body} } }`
    case 'class':
      return `class __Validate__ { ${body} }`
    default:
      return body
  }
}

function isValidIdentifier(name: string): boolean {
  return /^[a-zA-Z_$][a-zA-Z0-9_$]*$/.test(name)
}

function renameSymbolInCode(
  code: string,
  symbol: CodeSymbol,
  newName: string
): string {
  // Simple implementation - replace name in signature and body
  // Real implementation would use scope-aware renaming
  let result = code

  // Replace in signature area
  const signatureStart = symbol.byteRange.start
  const signatureEnd = signatureStart + symbol.signature.length
  const signaturePart = code.slice(signatureStart, signatureEnd)
  const newSignature = signaturePart.replace(symbol.name, newName)

  result = replaceRange(result, { start: signatureStart, end: signatureEnd }, newSignature)

  return result
}

function addParameterToFunction(
  code: string,
  symbol: CodeSymbol,
  param: ParameterDef
): string {
  // Find the parameter list in the signature
  const paramMatch = symbol.signature.match(/\(([^)]*)\)/)
  if (!paramMatch) {
    return code
  }

  const existingParams = paramMatch[1]
  const newParam = param.defaultValue
    ? `${param.name}: ${param.type} = ${param.defaultValue}`
    : `${param.name}: ${param.type}`

  const newParams = existingParams
    ? `${existingParams}, ${newParam}`
    : newParam

  const newSignature = symbol.signature.replace(
    /\([^)]*\)/,
    `(${newParams})`
  )

  // Update the code
  const signatureStart = symbol.byteRange.start
  const signatureEnd = signatureStart + symbol.signature.length

  return replaceRange(code, { start: signatureStart, end: signatureEnd }, newSignature)
}

function generateSymbolCode(def: NewSymbolDef): string {
  const docstring = def.docstring
    ? `/**\n * ${def.docstring}\n */\n`
    : ''

  switch (def.type) {
    case 'function':
      return `${docstring}${def.signature} {\n${indentBody(def.body)}\n}`
    case 'class':
      return `${docstring}${def.signature} {\n${indentBody(def.body)}\n}`
    case 'interface':
      return `${docstring}${def.signature} {\n${indentBody(def.body)}\n}`
    case 'type':
      return `${docstring}${def.signature}`
    default:
      return `${docstring}${def.signature} {\n${indentBody(def.body)}\n}`
  }
}

function insertSymbol(
  code: string,
  parent: AccessControlledSymbol | null,
  newCode: string
): string {
  if (parent) {
    // Insert before the closing brace of parent
    const insertPoint = parent.byteRange.end - 1
    return (
      code.slice(0, insertPoint) +
      '\n' + indentBody(newCode) + '\n' +
      code.slice(insertPoint)
    )
  } else {
    // Insert at end of file
    return code + '\n\n' + newCode + '\n'
  }
}
```

---

## Config File Specification

Create a `.symbol-access.yaml` or `.symbol-access.json` file in your project:

### YAML Format

```yaml
# .symbol-access.yaml

# Default access level for all symbols
default: editable

# Override by symbol type
byType:
  interface: readonly    # Interfaces are contracts, don't modify
  type: readonly         # Type definitions are readonly
  enum: readonly         # Enums are typically stable
  class: editable        # Classes can be modified
  function: editable     # Functions can be modified
  method: editable       # Methods can be modified

# Override by specific symbol name (supports glob patterns)
byName:
  # Security-sensitive functions are invisible
  "handleAuthentication": invisible
  "validateCredentials": invisible
  "encryptPassword": invisible

  # Internal implementations are invisible
  "_*": invisible              # All private symbols (underscore prefix)
  "internal*": invisible       # All internal symbols

  # Public API is readonly
  "public*": readonly
  "API*": readonly

  # Specific functions that need protection
  "DatabaseConnection": readonly
  "ConfigLoader": readonly

  # Test helpers are fully editable
  "test*": editable
  "mock*": editable
  "*Spec": editable

# Override by parent symbol
byParent:
  # Everything inside SecurityModule is invisible
  SecurityModule: invisible

  # Everything inside PublicAPI is readonly
  PublicAPI: readonly

  # Everything inside TestUtils is editable
  TestUtils: editable
```

### JSON Format

```json
{
  "default": "editable",

  "byType": {
    "interface": "readonly",
    "type": "readonly",
    "enum": "readonly"
  },

  "byName": {
    "handleAuthentication": "invisible",
    "validateCredentials": "invisible",
    "_*": "invisible",
    "public*": "readonly"
  },

  "byParent": {
    "SecurityModule": "invisible",
    "PublicAPI": "readonly"
  }
}
```

### Loading Config

```typescript
import * as fs from 'fs'
import * as path from 'path'
import * as yaml from 'yaml'

function loadAccessConfig(projectRoot: string): SymbolAccessConfig {
  const yamlPath = path.join(projectRoot, '.symbol-access.yaml')
  const jsonPath = path.join(projectRoot, '.symbol-access.json')

  if (fs.existsSync(yamlPath)) {
    const content = fs.readFileSync(yamlPath, 'utf-8')
    return yaml.parse(content) as SymbolAccessConfig
  }

  if (fs.existsSync(jsonPath)) {
    const content = fs.readFileSync(jsonPath, 'utf-8')
    return JSON.parse(content) as SymbolAccessConfig
  }

  // Default config if none exists
  return {
    default: 'editable',
    byType: {
      interface: 'readonly',
      type: 'readonly',
    },
    byName: {
      '_*': 'invisible',
    },
  }
}
```

---

## Complete Example

Here's a complete working example that ties everything together:

```typescript
// ai-symbol-editor.ts

import { chunk } from 'code-chunk'
import * as fs from 'fs'
import * as yaml from 'yaml'

// ============================================================================
// Types
// ============================================================================

type AccessLevel = 'invisible' | 'readonly' | 'editable'
type SymbolType = 'function' | 'method' | 'class' | 'interface' | 'type' | 'enum'

interface CodeSymbol {
  name: string
  type: SymbolType
  signature: string
  body: string
  docstring: string | null
  parent: string | null
  byteRange: { start: number; end: number }
  lineRange: { start: number; end: number }
  children: CodeSymbol[]
}

interface AccessControlledSymbol extends CodeSymbol {
  access: AccessLevel
}

interface SymbolAccessConfig {
  default: AccessLevel
  byType?: Partial<Record<SymbolType, AccessLevel>>
  byName?: Record<string, AccessLevel>
  byParent?: Record<string, AccessLevel>
}

interface VisibleSymbol {
  name: string
  qualifiedName: string
  type: SymbolType
  signature: string
  docstring: string | null
  access: 'readonly' | 'editable'
  parent: string | null
  children: string[]
  body?: string // Only included for editable symbols
}

interface OperationResult {
  success: boolean
  error?: string
  updatedCode?: string
}

// ============================================================================
// AI Symbol Editor Class
// ============================================================================

export class AISymbolEditor {
  private sourceCode: string
  private filepath: string
  private symbols: Map<string, AccessControlledSymbol>
  private config: SymbolAccessConfig

  private constructor(
    filepath: string,
    sourceCode: string,
    symbols: Map<string, AccessControlledSymbol>,
    config: SymbolAccessConfig
  ) {
    this.filepath = filepath
    this.sourceCode = sourceCode
    this.symbols = symbols
    this.config = config
  }

  // Factory method to create editor
  static async create(
    filepath: string,
    sourceCode: string,
    config: SymbolAccessConfig
  ): Promise<AISymbolEditor> {
    const parsedSymbols = await parseFileToSymbols(filepath, sourceCode)
    const controlledSymbols = applyAccessControl(parsedSymbols, config)
    return new AISymbolEditor(filepath, sourceCode, controlledSymbols, config)
  }

  // ---- READ OPERATIONS (always allowed for visible symbols) ----

  listSymbols(): VisibleSymbol[] {
    return Array.from(this.symbols.values()).map(s => this.toVisible(s))
  }

  getSymbol(name: string): VisibleSymbol | null {
    const symbol = this.symbols.get(name)
    return symbol ? this.toVisible(symbol) : null
  }

  getSymbolBody(name: string): string | null {
    const symbol = this.symbols.get(name)
    if (!symbol) return null
    if (symbol.access !== 'editable') return null
    return symbol.body
  }

  searchSymbols(query: string): VisibleSymbol[] {
    const results: VisibleSymbol[] = []
    const lowerQuery = query.toLowerCase()

    for (const symbol of this.symbols.values()) {
      if (
        symbol.name.toLowerCase().includes(lowerQuery) ||
        symbol.signature.toLowerCase().includes(lowerQuery) ||
        symbol.docstring?.toLowerCase().includes(lowerQuery)
      ) {
        results.push(this.toVisible(symbol))
      }
    }

    return results
  }

  // ---- WRITE OPERATIONS (only for editable symbols) ----

  replaceSymbolBody(name: string, newBody: string): OperationResult {
    const symbol = this.symbols.get(name)

    if (!symbol) {
      return { success: false, error: `Symbol '${name}' not found` }
    }

    if (symbol.access !== 'editable') {
      return {
        success: false,
        error: `Symbol '${name}' is ${symbol.access} and cannot be modified`
      }
    }

    // Reconstruct the symbol with new body
    const reconstructed = this.reconstructSymbol(symbol, newBody)

    // Apply change
    this.sourceCode = this.replaceRange(symbol.byteRange, reconstructed)

    // Update symbol
    symbol.body = newBody

    return { success: true, updatedCode: this.sourceCode }
  }

  renameSymbol(oldName: string, newName: string): OperationResult {
    const symbol = this.symbols.get(oldName)

    if (!symbol) {
      return { success: false, error: `Symbol '${oldName}' not found` }
    }

    if (symbol.access !== 'editable') {
      return {
        success: false,
        error: `Symbol '${oldName}' is ${symbol.access} and cannot be renamed`
      }
    }

    if (!this.isValidIdentifier(newName)) {
      return { success: false, error: `'${newName}' is not a valid identifier` }
    }

    // Update signature
    const newSignature = symbol.signature.replace(
      new RegExp(`\\b${symbol.name}\\b`),
      newName
    )

    // Reconstruct with new name
    symbol.signature = newSignature
    symbol.name = newName

    // Update the code
    const reconstructed = this.reconstructSymbol(symbol, symbol.body)
    this.sourceCode = this.replaceRange(symbol.byteRange, reconstructed)

    // Update registry
    this.symbols.delete(oldName)
    const qualifiedName = symbol.parent ? `${symbol.parent}.${newName}` : newName
    this.symbols.set(qualifiedName, symbol)

    return { success: true, updatedCode: this.sourceCode }
  }

  deleteSymbol(name: string): OperationResult {
    const symbol = this.symbols.get(name)

    if (!symbol) {
      return { success: false, error: `Symbol '${name}' not found` }
    }

    if (symbol.access !== 'editable') {
      return {
        success: false,
        error: `Symbol '${name}' is ${symbol.access} and cannot be deleted`
      }
    }

    // Remove from code
    this.sourceCode = this.deleteRange(symbol.byteRange)

    // Remove from registry
    this.symbols.delete(name)

    return { success: true, updatedCode: this.sourceCode }
  }

  // ---- UTILITY METHODS ----

  getSourceCode(): string {
    return this.sourceCode
  }

  private toVisible(symbol: AccessControlledSymbol): VisibleSymbol {
    const visible: VisibleSymbol = {
      name: symbol.name,
      qualifiedName: symbol.parent ? `${symbol.parent}.${symbol.name}` : symbol.name,
      type: symbol.type,
      signature: symbol.signature,
      docstring: symbol.docstring,
      access: symbol.access,
      parent: symbol.parent,
      children: symbol.children.map(c => c.name),
    }

    // Only include body for editable symbols
    if (symbol.access === 'editable') {
      visible.body = symbol.body
    }

    return visible
  }

  private replaceRange(
    range: { start: number; end: number },
    replacement: string
  ): string {
    return (
      this.sourceCode.slice(0, range.start) +
      replacement +
      this.sourceCode.slice(range.end)
    )
  }

  private deleteRange(range: { start: number; end: number }): string {
    let end = range.end
    // Also remove trailing newline
    if (this.sourceCode[end] === '\n') end++
    return this.sourceCode.slice(0, range.start) + this.sourceCode.slice(end)
  }

  private reconstructSymbol(symbol: CodeSymbol, body: string): string {
    const indent = '  '
    const indentedBody = body
      .split('\n')
      .map(line => indent + line)
      .join('\n')

    switch (symbol.type) {
      case 'function':
      case 'method':
        return `${symbol.signature} {\n${indentedBody}\n}`
      case 'class':
        return `${symbol.signature} {\n${indentedBody}\n}`
      default:
        return body
    }
  }

  private isValidIdentifier(name: string): boolean {
    return /^[a-zA-Z_$][a-zA-Z0-9_$]*$/.test(name)
  }
}

// ============================================================================
// Helper Functions
// ============================================================================

async function parseFileToSymbols(
  filepath: string,
  code: string
): Promise<CodeSymbol[]> {
  const chunks = await chunk(filepath, code, {
    maxChunkSize: 100000,
    contextMode: 'full',
  })

  const symbols: CodeSymbol[] = []
  const seen = new Set<string>()

  for (const c of chunks) {
    for (const entity of c.context.entities) {
      const key = `${entity.name}:${entity.lineRange?.start ?? 0}`
      if (seen.has(key)) continue
      seen.add(key)

      if (!isValidSymbolType(entity.type)) continue

      symbols.push({
        name: entity.name,
        type: entity.type as SymbolType,
        signature: entity.signature ?? entity.name,
        body: code.slice(c.byteRange.start, c.byteRange.end),
        docstring: entity.docstring ?? null,
        parent: c.context.scope[0]?.name ?? null,
        byteRange: c.byteRange,
        lineRange: entity.lineRange ?? c.lineRange,
        children: [],
      })
    }
  }

  return symbols
}

function isValidSymbolType(type: string): type is SymbolType {
  return ['function', 'method', 'class', 'interface', 'type', 'enum'].includes(type)
}

function applyAccessControl(
  symbols: CodeSymbol[],
  config: SymbolAccessConfig
): Map<string, AccessControlledSymbol> {
  const result = new Map<string, AccessControlledSymbol>()

  for (const symbol of symbols) {
    const qualifiedName = symbol.parent
      ? `${symbol.parent}.${symbol.name}`
      : symbol.name

    const access = resolveAccess(qualifiedName, symbol, config)

    if (access === 'invisible') continue

    result.set(qualifiedName, {
      ...symbol,
      access,
      children: symbol.children.filter(child => {
        const childQualified = `${qualifiedName}.${child.name}`
        return resolveAccess(childQualified, child, config) !== 'invisible'
      }),
    })
  }

  return result
}

function resolveAccess(
  qualifiedName: string,
  symbol: CodeSymbol,
  config: SymbolAccessConfig
): AccessLevel {
  // Check byName (with glob support)
  for (const [pattern, access] of Object.entries(config.byName ?? {})) {
    if (matchGlob(qualifiedName, pattern) || matchGlob(symbol.name, pattern)) {
      return access
    }
  }

  // Check byParent
  if (symbol.parent && config.byParent?.[symbol.parent]) {
    return config.byParent[symbol.parent]
  }

  // Check byType
  if (config.byType?.[symbol.type]) {
    return config.byType[symbol.type]!
  }

  return config.default
}

function matchGlob(name: string, pattern: string): boolean {
  const regex = new RegExp(
    '^' + pattern.replace(/\*/g, '.*').replace(/\?/g, '.') + '$'
  )
  return regex.test(name)
}

// ============================================================================
// Usage Example
// ============================================================================

async function main() {
  // Example source code
  const sourceCode = `
interface UserAPI {
  getUser(id: string): Promise<User>
  updateUser(id: string, data: UserUpdate): Promise<User>
}

class UserService implements UserAPI {
  private db: Database

  constructor(db: Database) {
    this.db = db
  }

  async getUser(id: string): Promise<User> {
    return this.db.query('SELECT * FROM users WHERE id = ?', [id])
  }

  async updateUser(id: string, data: UserUpdate): Promise<User> {
    await this.db.update('users', id, data)
    return this.getUser(id)
  }

  private async _validateCredentials(password: string): Promise<boolean> {
    // Security-sensitive code
    return true
  }
}

function publicHelper(): void {
  console.log('Helper function')
}
`

  // Load config
  const config: SymbolAccessConfig = {
    default: 'editable',
    byType: {
      interface: 'readonly',
    },
    byName: {
      '_*': 'invisible',      // Private methods invisible
      'constructor': 'readonly',
    },
  }

  // Create editor
  const editor = await AISymbolEditor.create(
    'src/user-service.ts',
    sourceCode,
    config
  )

  // List all visible symbols
  console.log('=== Visible Symbols ===')
  for (const symbol of editor.listSymbols()) {
    console.log(`${symbol.access.padEnd(10)} ${symbol.type.padEnd(10)} ${symbol.qualifiedName}`)
  }

  // Try to modify an editable symbol
  console.log('\n=== Modifying getUser ===')
  const result = editor.replaceSymbolBody(
    'UserService.getUser',
    `const user = await this.db.query('SELECT * FROM users WHERE id = ?', [id])
console.log('Fetched user:', user.id)
return user`
  )

  if (result.success) {
    console.log('Success! Updated code:')
    console.log(result.updatedCode)
  } else {
    console.log('Failed:', result.error)
  }

  // Try to modify a readonly symbol (should fail)
  console.log('\n=== Trying to modify readonly UserAPI ===')
  const readonlyResult = editor.replaceSymbolBody('UserAPI', 'new content')
  console.log('Result:', readonlyResult.success ? 'Success' : `Failed: ${readonlyResult.error}`)

  // Search for symbols
  console.log('\n=== Searching for "User" ===')
  for (const symbol of editor.searchSymbols('User')) {
    console.log(`  ${symbol.type}: ${symbol.name}`)
  }
}

main().catch(console.error)
```

---

## Advanced Patterns

### Pattern 1: Per-Directory Access Control

```yaml
# .symbol-access.yaml
extends:
  - "./src/api/.symbol-access.yaml"
  - "./src/internal/.symbol-access.yaml"

default: editable
```

```yaml
# src/api/.symbol-access.yaml
default: readonly
byName:
  "*Controller": editable
```

```yaml
# src/internal/.symbol-access.yaml
default: invisible
byName:
  "test*": editable
```

### Pattern 2: Role-Based Access

```typescript
type Role = 'viewer' | 'developer' | 'admin'

function getConfigForRole(role: Role): SymbolAccessConfig {
  switch (role) {
    case 'viewer':
      return {
        default: 'readonly',
        byName: { '_*': 'invisible' },
      }
    case 'developer':
      return {
        default: 'editable',
        byType: { interface: 'readonly' },
        byName: { '_*': 'invisible' },
      }
    case 'admin':
      return {
        default: 'editable',
      }
  }
}
```

### Pattern 3: AI Tool Schema for LLMs

```typescript
// Tool definitions for Claude/GPT function calling
const symbolEditorTools = [
  {
    name: 'list_symbols',
    description: 'List all visible code symbols in the file',
    parameters: {},
  },
  {
    name: 'get_symbol',
    description: 'Get details about a specific symbol by name',
    parameters: {
      type: 'object',
      properties: {
        name: {
          type: 'string',
          description: 'The qualified name of the symbol (e.g., "UserService.getUser")',
        },
      },
      required: ['name'],
    },
  },
  {
    name: 'replace_symbol_body',
    description: 'Replace the body of an editable symbol',
    parameters: {
      type: 'object',
      properties: {
        name: {
          type: 'string',
          description: 'The qualified name of the symbol',
        },
        new_body: {
          type: 'string',
          description: 'The new body content (code inside the braces)',
        },
      },
      required: ['name', 'new_body'],
    },
  },
  {
    name: 'rename_symbol',
    description: 'Rename an editable symbol',
    parameters: {
      type: 'object',
      properties: {
        old_name: { type: 'string' },
        new_name: { type: 'string' },
      },
      required: ['old_name', 'new_name'],
    },
  },
  {
    name: 'search_symbols',
    description: 'Search for symbols matching a query',
    parameters: {
      type: 'object',
      properties: {
        query: {
          type: 'string',
          description: 'Search query to match against symbol names, signatures, or docstrings',
        },
      },
      required: ['query'],
    },
  },
]
```

### Pattern 4: Change Validation Pipeline

```typescript
interface ChangeValidator {
  validate(before: string, after: string): ValidationResult
}

interface ValidationResult {
  valid: boolean
  errors: string[]
  warnings: string[]
}

// Compose multiple validators
const validators: ChangeValidator[] = [
  new SyntaxValidator(),        // Ensure code parses
  new TypeCheckValidator(),     // Run TypeScript type checker
  new LintValidator(),          // Run ESLint
  new SecurityValidator(),      // Check for security issues
  new TestValidator(),          // Ensure tests still pass
]

async function validateChange(
  before: string,
  after: string
): Promise<ValidationResult> {
  const allErrors: string[] = []
  const allWarnings: string[] = []

  for (const validator of validators) {
    const result = await validator.validate(before, after)
    allErrors.push(...result.errors)
    allWarnings.push(...result.warnings)

    // Stop on first error
    if (result.errors.length > 0) break
  }

  return {
    valid: allErrors.length === 0,
    errors: allErrors,
    warnings: allWarnings,
  }
}
```

---

## Summary

This architecture provides:

1. **Semantic Understanding**: Code is parsed into meaningful symbols, not arbitrary text chunks
2. **Controlled Access**: Fine-grained control over what the AI can see and modify
3. **Type Safety**: Structured operations prevent syntax errors
4. **Auditability**: All changes go through defined operations that can be logged
5. **Flexibility**: Config file allows project-specific access policies

The key insight is that by forcing the AI to work through a structured symbol interface rather than raw text, you gain both safety and precision in AI-assisted code modifications.
