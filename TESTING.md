# Testing google.protobuf.Any Type Encoding

## Current Status

✅ **camelCase → snake_case conversion is working correctly**
✅ **Debug logging has been added to trace the encoding process**
✅ **Build successful**

## How to Test Your CreateConfig Request

### 1. Correct Enum Values

**IMPORTANT**: You must use the **exact enum names** from your proto definition, not shortened versions.

Your proto defines:
```protobuf
enum SourceType {
  NONE_TYPE = 0;
  TRIGGER_TYPE = 1;
  OPEN_API_TYPE = 2;      // ← Full name required
  NBA_FLOW_TYPE = 3;
  REFERRAL_TYPE = 4;
}

enum ProcessorType {
  DEFAULT = 0;
  REFERRAL = 1;
  P2P = 2;
  NONE = 3;
  PROGRESS = 4;
}
```

### 2. Corrected Request Payload

Use this request (note the enum value changes):

```json
{
  "requestId": "test-12345",
  "scenarioCode": "FILTER_SEGMENT_DEV_TEST",
  "configType": "TASK_CONFIG",
  "configData": {
    "@type": "type.googleapis.com/mega.task.api.TaskConfigData",
    "configs": [
      {
        "configId": 0,
        "scenarioCode": "FILTER_SEGMENT_DEV_TEST",
        "taskId": "CHECK_IN",
        "taskName": "CHECK IN",
        "enabled": true,
        "displayId": 2536,
        "collectionIds": [1],
        "segmentCodes": [],
        "processorType": "DEFAULT",
        "processorInfo": "{\"bypassDuplicatedTrans\":false}",
        "limitId": 2,
        "filterIds": [],
        "resolveIds": [],
        "sourceTriggerIds": [],
        "sourceTypes": ["OPEN_API_TYPE"],     ← CHANGED: Was "OPEN_API"
        "pushCommonTrigger": false,
        "extraInfo": {},
        "interactiveMode": false,
        "interactiveTaskValidityDays": 30,
        "rewardClaimType": "MANUAL",
        "filterSegmentCodes": ["0_JACK"]
      }
    ]
  }
}
```

### 3. Check the Console Output

When you run this request in n8n, check the n8n logs (or Docker logs if using Docker). You should see:

```
[Any Encoding] Type: mega.task.api.TaskConfigData
[Any Encoding] Original fields (first 500 chars): {"configs":[{"configId":0,"scenarioCode":"FILTER_SEGMENT_DEV_TEST"...
[Any Encoding] Converted fields (first 500 chars): {"configs":[{"config_id":0,"scenario_code":"FILTER_SEGMENT_DEV_TEST"...
[Any Encoding] Successfully encoded mega.task.api.TaskConfigData, buffer size: XXX bytes
```

If you see an error like:
```
Message verification failed for mega.task.api.TaskConfigData: ...
```

This means either:
1. Enum values don't match the proto definition
2. Required fields are missing
3. Field types don't match

### 4. Why Kreya Works

Kreya likely:
- Uses the proto definition directly to validate inputs
- Auto-completes enum values with their full names
- May use numeric enum values internally (0, 1, 2) instead of strings

When you type "OPEN_API" in Kreya, it might auto-complete to "OPEN_API_TYPE" or convert it to the numeric value `2`.

### 5. Enum Value Reference

For your request, use these exact values:

| Field | Your Value | Correct Proto Enum |
|-------|-----------|-------------------|
| `processorType` | "DEFAULT" | ✓ Correct |
| `sourceTypes` | ~~"OPEN_API"~~ | "OPEN_API_TYPE" ← Must change |
| `rewardClaimType` | "MANUAL" | ✓ Correct |

### 6. Alternative: Use Enum Numbers

Instead of string enum names, you can use the numeric values:

```json
{
  "sourceTypes": [2],              // ← 2 = OPEN_API_TYPE
  "processorType": 0,              // ← 0 = DEFAULT
  "rewardClaimType": 1             // ← 1 = MANUAL
}
```

However, strings are more readable and are what proto-loader expects with `enums: String` option.

## Debugging Steps

If it still doesn't work:

1. **Check n8n logs** for the debug output showing field conversion
2. **Verify enum values** match your proto definition exactly
3. **Check for typos** in field names (though camelCase is now auto-converted)
4. **Try with minimal data** first - single config with only required fields
5. **Compare with a working GetConfig response** to see the exact format the server expects

## Removing Debug Logging

Once it works, you can remove the debug console.log statements from:
`src/helpers/grpcClient.ts` lines 339-341 and 355

## Expected Behavior

✅ **Request encoding**: camelCase fields → auto-converted to snake_case → protobufjs encoding → binary Buffer
✅ **Response decoding**: binary Buffer → protobufjs decoding → camelCase fields (already working)
✅ **Consistency**: Both directions use camelCase in JSON, snake_case internally
