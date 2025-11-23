# n8n-nodes-grpc Usage Examples

## Installation

```bash
cd n8n-nodes-grpc
npm install
npm run build
```

Then link to your n8n instance:
```bash
cd ~/.n8n/custom
npm link /path/to/n8n-nodes-grpc
```

## Example Proto Definition

### helloworld.proto
```protobuf
syntax = "proto3";

package helloworld;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloResponse);
  rpc SayHelloStream (HelloRequest) returns (stream HelloResponse);
}

message HelloRequest {
  string name = 1;
  int32 count = 2;
}

message HelloResponse {
  string message = 1;
  string timestamp = 2;
}
```

### common.proto (for import example)
```protobuf
syntax = "proto3";

package common;

message Metadata {
  string request_id = 1;
  string client_version = 2;
}
```

### service.proto (importing common.proto)
```protobuf
syntax = "proto3";

package myservice;

import "common.proto";

service UserService {
  rpc GetUser (GetUserRequest) returns (GetUserResponse);
  rpc ListUsers (ListUsersRequest) returns (stream User);
}

message GetUserRequest {
  string user_id = 1;
  common.Metadata metadata = 2;
}

message GetUserResponse {
  User user = 1;
}

message ListUsersRequest {
  int32 page_size = 1;
  string page_token = 2;
}

message User {
  string id = 1;
  string name = 2;
  string email = 3;
}
```

## Credentials Configuration

### Using n8n Credentials UI

1. Go to **Settings** → **Credentials** → **New**
2. Search for "gRPC API"
3. Fill in:
   - **Host**: `my-grpc-service.example.com:443`
   - **Use TLS**: `true`
   - **Metadata**:
     - Key: `Authorization`, Value: `Bearer your-token`
     - Key: `x-request-id`, Value: `{{$guid}}`
   - **Protobuf Definitions**:
     - File 1: `helloworld.proto` with content above
     - File 2: (add more if you have imports)

### Credentials JSON Example
```json
{
  "host": "localhost:50051",
  "useTls": false,
  "metadata": {
    "entries": [
      { "key": "Authorization", "value": "Bearer test-token" }
    ]
  },
  "protoFiles": {
    "files": [
      {
        "filename": "helloworld.proto",
        "content": "syntax = \"proto3\";\n\npackage helloworld;\n\nservice Greeter {\n  rpc SayHello (HelloRequest) returns (HelloResponse);\n}\n\nmessage HelloRequest {\n  string name = 1;\n}\n\nmessage HelloResponse {\n  string message = 1;\n}"
      }
    ]
  }
}
```

## Node Configuration

### Mode 1: Using Credentials

1. Add the **gRPC** node to your workflow
2. Set **Configuration Mode**: `Use Credentials`
3. Select your gRPC credentials
4. **Service**: Auto-populated dropdown (e.g., `helloworld.Greeter`)
5. **Method**: Auto-populated dropdown (e.g., `SayHello`)
6. **Request Body**: Auto-filled skeleton, edit as needed:
   ```json
   {
     "name": "World",
     "count": 1
   }
   ```

### Mode 2: Override Configuration

1. Add the **gRPC** node to your workflow
2. Set **Configuration Mode**: `Override / Define Here`
3. Fill in:
   - **Host**: `localhost:50051`
   - **Use TLS**: `false`
   - **Metadata**: Add key-value pairs
   - **Protobuf Definitions**: Paste your proto content
4. Select **Service** and **Method**
5. Edit **Request Body**

## Dynamic Request Bodies

Use n8n expressions to dynamically fill request fields:

```json
{
  "name": "={{ $json.userName }}",
  "count": "={{ $json.repeatCount || 1 }}"
}
```

## Options

- **Timeout (ms)**: Request timeout (default: 30000)
- **Response Format**:
  - `JSON`: Parse response as JSON object
  - `Raw`: Return raw protobuf response

## Example Workflow

```json
{
  "nodes": [
    {
      "parameters": {
        "configMode": "useCredentials",
        "service": "helloworld.Greeter",
        "method": "SayHello",
        "requestBody": "{\"name\": \"n8n User\"}",
        "options": {
          "timeout": 10000
        }
      },
      "name": "gRPC Call",
      "type": "n8n-nodes-grpc.grpc",
      "typeVersion": 1,
      "position": [250, 300],
      "credentials": {
        "grpcApi": {
          "id": "1",
          "name": "My gRPC Service"
        }
      }
    }
  ]
}
```

## Streaming Support

Server streaming methods are supported. Each response in the stream becomes a separate output item:

1. Select a streaming method (e.g., `SayHelloStream`)
2. The node will output multiple items, one per stream response
3. Use n8n's Split In Batches or other nodes to process each item

## Troubleshooting

### "Service not found"
- Ensure your proto files are correctly formatted
- Check that the service name includes the package (e.g., `helloworld.Greeter`)

### "Method not found"
- Verify the method exists in the selected service
- Method names are case-sensitive

### "Connection refused"
- Verify the host:port is correct
- Check if TLS setting matches your server configuration
- Ensure the gRPC server is running

### "Proto parse error"
- Validate your proto syntax
- Ensure all imported files are included in the proto files list
- Check that import filenames match exactly
