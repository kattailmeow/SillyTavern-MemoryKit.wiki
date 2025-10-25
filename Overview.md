## SillyTavern‐MemoryKit Wiki

Hi hi! Welcome welcome 🥰

> This wiki is for contributors who wants to play with Kat's lovely code xD
>
> For simple installation, please go to the [main page](https://github.com/kattailmeow/SillyTavern-MemoryKit). The README.md section should be enough to help you use this extension.
>
> 这里是给想和Kat的代码玩的朋友们看的技术相关项目说明哈
>
> 需要无脑下载的话请去[项目主页](https://github.com/kattailmeow/SillyTavern-MemoryKit), 那个巨大的READEME.md足够教咱们不码代码地下载更新使用了哈

## Development Status

**Current Phase**: 1.3 (Message Range Fetcher)  
**Next**: Regex Preprocessor, Story-time Parser, Staged Batch Objects

### 🧪 Experimental Features
- Feature flags system with DEV/RELEASE profiles
- Dual timestamp support (real + story time)
- Unlimited length attribute support
- Token-based message batching with carryover

### 🐛 Known Issues
- IndexedDB mocking in tests needs improvement
- Some edge cases in timestamp parsing
- Build script could be more robust

### 📝 Development Notes
- All core modules are in `src/` directory
- Tests are temporary and cleaned up after each phase
- Feature flags control experimental functionality
- Configuration is user-customizable via settings

## Development Setup

### Prerequisites

- SillyTavern running locally or in Docker
- Node.js 18+ and pnpm
- Git (for development)

### Quick Start

1. **Clone the dev repository**:
   ```bash
   git clone https://github.com/kattailmeow/SillyTavern-MemoryKit-Dev.git
   cd SillyTavern-MemoryKit-Dev
   ```

2. **Install dependencies**:
   ```bash
   pnpm install
   ```

3. **Build and test**:
   ```bash
   # Development build (with debug features)
   pnpm build:dev
   
   # Test specific phase
   node test-phase-1.1.1-1.1.2.js  # (if exists)
   ```

4. **Development workflow**:
   ```bash
   # Make changes to src/ files
   # Build to test
   pnpm build:dev
   # Copy dist/ to SillyTavern or mount in Docker
   ```

### Docker Development

Mount the entire project for live development:

```yaml
volumes:
  - "/path/to/SillyTavern-MemoryKit-Dev:/home/node/app/public/scripts/extensions/third-party/memory-dev:ro"
```

## Project Structure

```
src/
├── core/           # Core functionality
│   ├── config-manager.js      # User settings
│   ├── feature-flags.js       # Build profiles
│   ├── message-range-fetcher.js # Token batching
│   └── timestamp-manager.js   # Dual timestamps
├── store/          # Storage layer
│   └── memory-store.js        # IndexedDB operations
├── schemas/        # Data models
│   └── default-schema.js      # Object type definitions
├── integrations/   # SillyTavern bridge
│   ├── st-bridge.js           # API wrapper
│   └── sillytavern-integration.js # Extension entry
├── ui/            # User interface (planned)
├── workers/       # Web Workers (planned)
└── prompts/       # LLM templates (planned)
```

## Build Profiles

- **DEV**: Includes debug features, embeddings, performance monitoring
- **RELEASE**: Minimal build with only core functionality

### Scripts

```bash
pnpm dev              # Development build
pnpm build            # Production build
pnpm build:dev        # Development build (explicit)
pnpm build:release    # Production build (explicit)
```

## License

[Apache 2.0](https://github.com/kattailmeow/SillyTavern-MemoryKit/blob/main/LICENSE)
