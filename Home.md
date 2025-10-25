## SillyTavern‐MemoryKit Wiki

Hi hi! Welcome welcome 🥰

> This wiki is for contributors who wants to play with Kat's lovely code xD
>
> For simple installation, please go to the [main page](https://github.com/kattailmeow/SillyTavern-MemoryKit). The README.md section should be enough to help you use this extension.
>
> 这里是给想和Kat的代码玩的朋友们看的技术相关项目说明哈
>
> 需要无脑下载的话请去[项目主页](https://github.com/kattailmeow/SillyTavern-MemoryKit), 那个巨大的READEME.md足够教咱们不码代码地下载更新使用了哈

## Documentation

- **[Architecture Overview](Architecture)**: High-level design and component overview
- **[API Reference](API-Reference)**: Detailed API documentation for all modules
- **[Contributing Guidelines](Contributing)**: How to contribute to the project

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

## Quick Start

1. **Clone the repository**:
   ```bash
   git clone https://github.com/kattailmeow/SillyTavern-MemoryKit.git
   cd SillyTavern-MemoryKit
   ```

2. **Install dependencies**:
   ```bash
   pnpm install
   ```

3. **Build and test**:
   ```bash
   pnpm build:dev
   ```

4. **Set up SillyTavern**:
   - Copy `dist/` folder to your SillyTavern extensions directory
   - Or mount the project directory in Docker

## License

[Apache 2.0](https://github.com/kattailmeow/SillyTavern-MemoryKit/blob/main/LICENSE)