# Contributing Guidelines

## Getting Started

### Prerequisites
- Node.js 18+
- pnpm package manager
- Git
- SillyTavern running locally or in Docker

### Development Setup

1. **Fork and Clone**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/SillyTavern-MemoryKit.git
   cd SillyTavern-MemoryKit
   ```

2. **Install Dependencies**:
   ```bash
   pnpm install
   ```

3. **Build and Test**:
   ```bash
   pnpm build:dev
   ```

4. **Set up SillyTavern**:
   - Copy `dist/` folder to your SillyTavern extensions directory
   - Or mount the project directory in Docker

## Development Workflow

### Branch Strategy
- `main`: Stable, production-ready code
- `feature/*`: New features and enhancements
- `bugfix/*`: Bug fixes
- `hotfix/*`: Critical fixes

### Code Style
- Use meaningful variable and function names
- Add JSDoc comments for public APIs
- Follow existing code patterns
- Keep functions small and focused

### Testing
- Write tests for new functionality
- Test with different SillyTavern configurations
- Verify token counting accuracy
- Test with various message formats

### Commit Messages
Use conventional commit format:
```
type(scope): description

feat(core): add dual timestamp support
fix(store): resolve IndexedDB migration issue
docs(readme): update installation instructions
```

## Pull Request Process

1. **Create Feature Branch**:
   ```bash
   git checkout -b feature/amazing-feature
   ```

2. **Make Changes**:
   - Write code following project standards
   - Add tests if applicable
   - Update documentation

3. **Test Changes**:
   ```bash
   pnpm build:dev
   # Test in SillyTavern
   ```

4. **Commit Changes**:
   ```bash
   git add .
   git commit -m "feat(core): add amazing feature"
   ```

5. **Push and Create PR**:
   ```bash
   git push origin feature/amazing-feature
   ```

6. **Create Pull Request**:
   - Provide clear description
   - Link related issues
   - Include screenshots if UI changes

## Code Review Process

### For Contributors
- Respond to review feedback promptly
- Make requested changes
- Test changes thoroughly
- Update documentation as needed

### For Reviewers
- Check code quality and style
- Verify functionality works as expected
- Ensure tests are adequate
- Check documentation updates

## Issue Reporting

### Bug Reports
Include:
- SillyTavern version
- MemoryKit version
- Steps to reproduce
- Expected vs actual behavior
- Error messages/logs
- System information

### Feature Requests
Include:
- Use case description
- Proposed solution
- Alternative solutions considered
- Impact assessment

## Development Phases

### Current Phase: 1.3 (Message Range Fetcher)
- ✅ IndexedDB store skeleton
- ✅ Default schema seeds
- ✅ Message range fetcher
- 🔄 Regex preprocessor (next)
- 📋 Story-time parser
- 📋 Staged batch objects

### Upcoming Phases
- Phase 2: LLM Analyzer
- Phase 3: Semantic Matching
- Phase 4: Retrieval Engine
- Phase 5: UI Components

## Getting Help

- **Discord**: @ruri9820
- **GitHub Issues**: For bugs and feature requests
- **GitHub Discussions**: For questions and ideas
- **Wiki**: For technical documentation

## License

This project is licensed under Apache 2.0. By contributing, you agree that your contributions will be licensed under the same license.