# Architecture Overview

## High-Level Design

SillyTavern-MemoryKit follows a modular architecture with clear separation of concerns:

```
SillyTavern (host)
  └─ MemoryKit Extension
      ├─ Integration Layer (STBridge)
      │   • binds to getContext() API
      │   • hooks: onMessage, onInject, onDelete, onSwipe
      │   • token tools, world-info, request routers
      │
      ├─ Core Engine
      │   • TextPreprocessor (regex include/exclude)
      │   • ChunkScheduler (by floors / time / tokens, with carryover context)
      │   • Analyzer (LLMRouter + PromptTemplates + Profiles)
      │   • SemanticMatcher (synonyms, disambiguation)
      │   • RelevanceFetcher (rank + compose minimal snippets)
      │   • ChangeMonitor (diff + approvals, ping/boost/mute)
      │
      ├─ Memory DB (IndexedDB + JSON export)
      │   • object types, instances, attributes, metadata
      │   • lore segmentation: user_defined / lore_official / chat_learned
      │   • timestamps: real + in‑universe
      │
      └─ UI
          • Dashboard (browse/edit)
          • Analyzer Console (preview + batch)
          • Settings Panel (LLM, triggers, sharing)
          • DataDiff Viewer (audits)
          • Import/Export
```

## Core Components

### STBridge (`src/integrations/st-bridge.js`)
- Minimal wrapper around SillyTavern's `getContext()` API
- Provides clean interface for chat, tokenization, world-info, requests
- Ensures initialization before use

### Configuration Manager (`src/core/config-manager.js`)
- User-customizable settings
- Character limits with unlimited length support
- Time mode configuration (real/story/hybrid)
- Analysis profile selection

### Timestamp Manager (`src/core/timestamp-manager.js`)
- Dual timestamp support (real time + story time)
- Always records real time as reference
- Flexible time mode switching
- Story time parsing from character messages

### Message Range Fetcher (`src/core/message-range-fetcher.js`)
- Token-based message batching
- Carryover context support
- Efficient message slicing
- Integration with SillyTavern tokenizer

### Memory Store (`src/store/memory-store.js`)
- IndexedDB with versioned schema
- CRUD operations for all data types
- Migration support
- Export/import capabilities

### Default Schema (`src/schemas/default-schema.js`)
- Predefined object types (person, location, event)
- Attribute templates with rules
- Character limits and validation
- Extensible structure

## Data Flow

1. **Message Processing**: SillyTavern → STBridge → Message Range Fetcher
2. **Analysis**: Filtered messages → Analyzer → Structured data
3. **Storage**: Structured data → Memory Store → IndexedDB
4. **Retrieval**: Query → Relevance Fetcher → Minimal snippets
5. **Injection**: Snippets → SillyTavern → Prompt enhancement

## Feature Flags

The system uses feature flags to control functionality:

- **DEV Profile**: All features enabled, debug logging
- **RELEASE Profile**: Core features only, minimal logging

Flags control:
- Embedding functionality
- Background processing
- World-info merging
- Bulk operations
- Debug logging
- Performance monitoring