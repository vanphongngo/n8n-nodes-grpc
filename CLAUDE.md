# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an n8n community node package for executing gRPC calls with dynamic protobuf parsing. The node allows n8n workflows to interact with any gRPC service by loading proto definitions at runtime.

## Build and Development Commands

### Build
```bash
npm run build          # Compile TypeScript and copy icons to dist/
npm run dev           # Watch mode - recompile on changes
```

### Code Quality
```bash
npm run lint          # Check for ESLint violations
npm run lint:fix      # Auto-fix ESLint violations
```

### Publishing
```bash
npm run prepublishOnly  # Runs build automatically before publish
```

## Architecture Overview

### Core Components

**1. Node Implementation** (`src/nodes/Grpc/Grpc.node.ts`)
- Main n8n node class implementing `INodeType`
- Handles n8n UI properties and parameter definitions
- Dual configuration mode: credentials OR inline settings
- Implements `execute()` for workflow processing and `loadOptions` methods for dynamic dropdowns
- Key feature: Parameters persist across mode switches (no `displayOptions` on connection/proto fields)

**2. Proto Parser** (`src/helpers/protoParser.ts`)
- Uses `protobufjs` for in-memory proto parsing
- Handles delimiter-based multi-file proto content: `[[=============== filename.proto ===============]]`
- Automatically includes Google well-known types (Any, Struct, Timestamp, Duration, Empty, Wrappers)
- Service and method discovery by walking the protobuf namespace tree
- Generates request skeletons with proper defaults for all field types

**3. gRPC Client** (`src/helpers/grpcClient.ts`)
- Uses `@grpc/grpc-js` and `@grpc/proto-loader` for actual gRPC communication
- Creates temporary file system to write protos for proto-loader (requires physical files)
- Handles both unary and server streaming RPC calls
- **Special handling for `google.protobuf.Any`**:
  - Encoding: Converts JSON with `@type` field to `{type_url, value}` binary format
  - Decoding: Converts binary back to JSON with `@type` field
  - Recursive processing to handle nested Any types
- Resource cleanup: Deletes temp directories on client close

**4. Credentials** (`src/credentials/GrpcApi.credentials.ts`)
- Stores reusable gRPC connection configurations
- Metadata stored as JSON object format
- Proto content uses delimiter-based format for multiple files

### Data Flow

1. **Configuration Loading**: `getConfig()` merges credentials + node parameters
2. **Proto Parsing**: Delimiter-based text → ProtoFile[] → protobufjs Root
3. **Service Discovery**: Root namespace → ServiceInfo[] → populate n8n dropdowns
4. **Client Creation**: Write protos to temp dir → proto-loader → grpc-js client
5. **Request Processing**: JSON → encode Any types → invoke gRPC method → decode Any types → JSON
6. **Cleanup**: Close client → delete temp directory

### google.protobuf.Any Handling

This is a complex feature requiring careful handling:

- **User Input Format** (JSON) - **Now supports camelCase throughout**:
  ```json
  {
    "requestId": "123",           // camelCase (top-level fields)
    "configData": {
      "@type": "type.googleapis.com/pkg.MyMessage",
      "fieldName": "value",       // camelCase (automatically converted internally)
      "nestedField": 123
    }
  }
  ```

- **Internal Wire Format** (protobuf binary):
  ```
  { type_url: "type.googleapis.com/pkg.MyMessage", value: Buffer }
  ```

- **Encoding**: `encodeAnyValue()` in grpcClient.ts:
  1. Extract @type and message fields
  2. Convert camelCase keys to snake_case (proto-loader uses camelCase, protobufjs expects snake_case)
  3. Lookup type, verify structure
  4. Encode to binary Buffer

- **Decoding**: `decodeAnyValue()` in grpcClient.ts - lookup type, decode binary to JSON (returns camelCase)
- **Case Conversion**: `convertKeysToSnakeCase()` recursively handles nested objects and arrays
- **Recursive**: Both request and response processing handle nested Any types
- **Backward Compatible**: If user sends snake_case, it remains unchanged (idempotent conversion)

### Temp Directory Management

Proto-loader requires physical files (can't load from strings), so:
1. Create temp directory: `fs.mkdtempSync(path.join(os.tmpdir(), 'n8n-grpc-'))`
2. Write Google well-known types first (with proper directory structure)
3. Write user proto files (create subdirectories as needed)
4. Load all proto paths with proto-loader
5. Always cleanup in `finally` block or on error

## File Organization

```
src/
├── nodes/Grpc/
│   └── Grpc.node.ts          # Main n8n node implementation
├── credentials/
│   └── GrpcApi.credentials.ts # Credential type definition
├── helpers/
│   ├── types.ts              # TypeScript interfaces
│   ├── protoParser.ts        # protobufjs parsing logic
│   └── grpcClient.ts         # gRPC client wrapper with Any handling
└── index.ts                  # Package entry point
```

## Important Implementation Details

### Proto File Delimiter Format

Multiple proto files use this delimiter pattern:
```
[[=============== filename.proto ===============]]
content here
[[=============== another.proto ===============]]
more content
```

- Regex: `/^\[\[=+\s*([^\]=]+\.proto)\s*=+\]\]\s*$/gm`
- Flexible equals count (1+ on each side)
- If no delimiters found, treats entire content as single "main.proto"

### Well-Known Types

Always included automatically in both:
- `protoParser.ts`: For protobufjs parsing and service discovery
- `grpcClient.ts`: For proto-loader file system writes

Types: Any, Struct, Timestamp, Duration, Empty, DoubleValue, FloatValue, Int64Value, UInt64Value, Int32Value, UInt32Value, BoolValue, StringValue, BytesValue

### n8n Integration Patterns

- **Dynamic Dropdowns**: Use `loadOptionsMethod` with `getServices` and `getMethods`
- **Method Dependencies**: `loadOptionsDependsOn: ['service']` ensures service is selected first
- **Error Handling**: Return error options in loadOptions methods rather than throwing
- **Parameter Persistence**: Connection settings stored without `displayOptions` so data persists when toggling credentials mode
- **Item Processing**: Loop through `items` array, process each with its own parameters

### Testing Strategy

No automated tests currently exist. Manual testing workflow:
1. Build the package: `npm run build`
2. Link locally or install in n8n instance
3. Test proto parsing with multi-file imports
4. Test google.protobuf.Any encoding/decoding
5. Test both unary and server streaming calls
6. Verify temp directory cleanup

## Common Development Tasks

### Adding Support for New gRPC Features

1. Check if proto-loader and grpc-js support it
2. Add parsing logic to protoParser.ts if needed
3. Add client invocation method to GrpcClientWrapper
4. Update node properties and execute() method
5. Test with real gRPC service

### Debugging Proto Parsing Issues

1. Check delimiter regex matches in parseDelimitedProtoContent()
2. Verify import resolution in parseProtoFiles()
3. Use protobufjs logging: `root.resolveAll()` will throw on missing types
4. Check that well-known types are included

### Debugging Any Type Issues

1. Log the input JSON before encodeAnyValue()
2. Verify @type URL format: `type.googleapis.com/package.MessageType`
3. Check that message type exists in proto definitions
4. Use try-catch blocks - encoding will throw on invalid structure
5. Test with protobufjs verify() before encoding

### Working with Temp Directories

- Always cleanup in `finally` block to prevent temp file leaks
- Create parent directories with `{recursive: true}`
- Use `rmSync` with `{recursive: true, force: true}` for cleanup
- Catch and ignore cleanup errors (files may already be deleted)

## n8n Node Development Resources

- [n8n Community Nodes Documentation](https://docs.n8n.io/integrations/community-nodes/)
- [n8n Node Development Guide](https://docs.n8n.io/integrations/creating-nodes/)
- Package must include `n8n` field in package.json with credentials and nodes paths
