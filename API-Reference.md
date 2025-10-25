# API Reference

## Core Modules

### STBridge (`src/integrations/st-bridge.js`)

#### `stBridge.init(context)`
Initialize the bridge with SillyTavern context.

**Parameters:**
- `context` (Object): SillyTavern's getContext() result

**Example:**
```javascript
const context = getContext();
stBridge.init(context);
```

#### `stBridge.chat()`
Get chat-related functions from SillyTavern.

**Returns:** Object with chat methods

#### `stBridge.tokenCount(text)`
Count tokens in text using SillyTavern's tokenizer.

**Parameters:**
- `text` (string): Text to count tokens for

**Returns:** Promise<number>

**Example:**
```javascript
const count = await stBridge.tokenCount("Hello world");
```

#### `stBridge.send(request)`
Send request through SillyTavern's request system.

**Parameters:**
- `request` (Object): Request configuration

**Returns:** Promise with response

### Configuration Manager (`src/core/config-manager.js`)

#### `configManager.getSetting(key)`
Get a configuration setting.

**Parameters:**
- `key` (string): Setting key

**Returns:** Promise<any>

**Example:**
```javascript
const maxLength = await configManager.getSetting('maxNameLength');
```

#### `configManager.setSetting(key, value)`
Set a configuration setting.

**Parameters:**
- `key` (string): Setting key
- `value` (any): Setting value

**Returns:** Promise<void>

#### `configManager.validateAttributeLength(attributeType, value)`
Validate attribute length against configured limits.

**Parameters:**
- `attributeType` (string): Type of attribute ('name', 'description', etc.)
- `value` (string): Value to validate

**Returns:** Promise<Object> with validation result

**Example:**
```javascript
const result = await configManager.validateAttributeLength('name', 'John Doe');
// Returns: { isValid: true, currentLength: 8, maxLength: 100, ... }
```

### Timestamp Manager (`src/core/timestamp-manager.js`)

#### `timestampManager.createTimestamp(mode)`
Create a new timestamp with dual time support.

**Parameters:**
- `mode` (string): Time mode ('real', 'story', 'hybrid')

**Returns:** Object with timestamp data

**Example:**
```javascript
const timestamp = timestampManager.createTimestamp('story');
// Returns: { realTime: '2024-01-15T10:30:00Z', storyTime: null, mode: 'story' }
```

#### `timestampManager.parseStoryTime(text)`
Parse story time from character message text.

**Parameters:**
- `text` (string): Character message text

**Returns:** Object with parsed time or null

**Example:**
```javascript
const storyTime = timestampManager.parseStoryTime("2024-01-15, 14:30 - I walked to the market");
// Returns: { start: "2024-01-15, 14:30", end: null }
```

### Message Range Fetcher (`src/core/message-range-fetcher.js`)

#### `getBatchByTokens(chatId, minTokens, carryoverK)`
Fetch message range based on token count.

**Parameters:**
- `chatId` (string): Chat identifier
- `minTokens` (number): Minimum token threshold
- `carryoverK` (number): Number of messages to carry over as context

**Returns:** Promise<Object> with batch information

**Example:**
```javascript
const batch = await getBatchByTokens('chat123', 1000, 5);
// Returns: { start: 10, end: 25, carryover: 5, messages: [...] }
```

### Memory Store (`src/store/memory-store.js`)

#### `memoryStore.init()`
Initialize the IndexedDB store.

**Returns:** Promise<void>

#### `memoryStore.createObjectType(objectType)`
Create a new object type.

**Parameters:**
- `objectType` (Object): Object type definition

**Returns:** Promise<string> (ID of created object type)

#### `memoryStore.createInstance(instance)`
Create a new instance.

**Parameters:**
- `instance` (Object): Instance data

**Returns:** Promise<string> (ID of created instance)

#### `memoryStore.getInstances(typeKey, characterId)`
Get instances filtered by type and character.

**Parameters:**
- `typeKey` (string, optional): Object type key
- `characterId` (string, optional): Character ID

**Returns:** Promise<Array> of instances

## Feature Flags (`src/core/feature-flags.js`)

#### `getBuildProfile()`
Get current build profile.

**Returns:** 'DEV' | 'RELEASE'

#### `getFeatureFlags()`
Get all feature flags and their states.

**Returns:** Object with flag states

**Example:**
```javascript
const flags = getFeatureFlags();
// Returns: { FF_EMBEDDING: true, FF_DEBUG_LOGGING: true, ... }
```

## Error Handling

All async functions return promises that may reject with error objects:

```javascript
try {
  const result = await configManager.getSetting('invalidKey');
} catch (error) {
  console.error('Configuration error:', error.message);
}
```

## Data Types

### ObjectType
```javascript
{
  id: string,
  key: string,        // e.g., "person", "location"
  label: string,      // Human-readable name
  description: string,
  attributes: Array<AttributeTemplate>,
  defaultSharing: SharingPolicy
}
```

### AttributeTemplate
```javascript
{
  id: string,
  key: string,        // Machine key
  label: string,      // Human-readable label
  valueKind: 'SCALAR' | 'LIST' | 'OBJECT',
  includeAttitude: boolean,
  includeStoryTime: boolean,
  required: boolean,
  maxLength: number,  // 0 = unlimited
  rules: Array<Rule>
}
```

### Instance
```javascript
{
  id: string,
  type: ObjectType,
  key: string,        // Unique identifier
  label: string,
  scope: SharingPolicy,
  values: Array<AttributeValue>,
  createdAt: string,  // ISO timestamp
  updatedAt: string   // ISO timestamp
}
```