# Introduction

This page is meant for developers that want to contribute. This has details on:
  * How to get the code
  * Modern architecture and build system
  * Code organization and navigation
  * Development workflow and contribution process
  * Technology stack and dependencies

# Get the Code

The project is now hosted on GitHub and uses Git for version control:

```bash
git clone https://github.com/fallenswordhelper/fallenswordhelper.git
cd fallenswordhelper
npm install
```

For development setup, see the [CONTRIBUTING.md](https://github.com/fallenswordhelper/fallenswordhelper/blob/master/CONTRIBUTING.md) file.

# Modern Architecture (2024+)

The codebase has been completely modernized from the original 5-file structure:

## Build System
- **Production**: Rollup with tree shaking and optimization
- **Development**: ESBuild for fast rebuilds with live reload
- **Commands**: `npm run watch` for development, `npm run build` for production

## Technology Stack
- **Module System**: ES6 modules with imports/exports
- **UI Framework**: Svelte 5 for interactive components
- **Storage**: IndexedDB via idb library (replaces GM_setValue/GM_getValue)
- **Templates**: Liquid.js for settings HTML generation
- **Analytics**: PostHog integration with Honeybadger error tracking
- **CSS**: CSSO minification, scoped styling

## File Structure

### Entry Points
- `src/calfSystem.js` - Main entry point, imports CSS and dispatches to chrome/dispatch
- `src/fallenswordhelper.user.js` - Userscript wrapper that loads the main module

### Core Systems
- `src/modules/chrome/dispatch.js` - Page routing and feature initialization
- `src/modules/chrome/pageSwitcher/` - Determines features to load based on current page
- `src/modules/_dataAccess/` - AJAX API interactions (files prefixed with `da`)
- `src/modules/common/` - Shared utilities and DOM helpers

### Feature Modules
- `src/modules/arena/` - Combat setup and participant management
- `src/modules/guild/` - Member management, inventory, combat tracking  
- `src/modules/profile/` - Equipment management, buff handling
- `src/modules/notepad/` - Data tables and tracking tools
- `src/modules/settings/` - Configuration UI using Liquid templates
- `src/modules/modal/` - Svelte-based modal dialog system

# Development Patterns & Style

## Code Organization
- **Utility-first approach**: Single-purpose functions in `src/modules/common/`
- **Modular architecture**: Features organized by game area
- **Component-based UI**: Svelte components for complex interactions
- **Tree shaking**: ES6 imports/exports for optimal bundle size

## Coding Standards
- **ES6+ syntax**: Modern JavaScript features
- **No jQuery dependency**: Pure JavaScript DOM manipulation
- **CSS separation**: Avoid CSS-in-JS, use separate .css files
- **File naming conventions**:
  - `da*` files: Data access layer functions
  - `inject*` files: DOM injection and page enhancement
  - `*.svelte` files: Svelte components
  - `mount*.svelte.js` files: Component mounting utilities

## Development Workflow
- **Branches**: Create feature branches, never commit directly to master
- **Live Development**: Use `npm run watch` for live reload during development
- **Code Formatting**: Prettier runs automatically via VSCode extension
- **Code Quality**: ESLint runs automatically via pre-commit hooks
- **Automated Checks**: Build and lint checks run automatically on commit

## Modern DOM Manipulation
The codebase has moved away from jQuery to modern approaches using utility functions from `src/modules/common/` and native DOM APIs with ES6 syntax.

## Storage
- **Modern**: IndexedDB via idb library for structured data
- **Legacy**: GM_setValue/GM_getValue still supported for simple values
- **Async/await**: Preferred over callbacks for asynchronous operations

# Contribution Process

## Getting Started
1. **Fork the repository** on GitHub
2. **Clone your fork** locally
3. **Create a feature branch** from master: `git checkout -b feature-name`
4. **Install dependencies**: `npm install`
5. **Start development server**: `npm run watch`

## Making Changes
1. **Follow code patterns** established in the codebase
2. **Check existing utilities** in `src/modules/common/` before creating new ones
3. **Use existing libraries** and frameworks already in the project
4. **Test your changes** with `npm run watch` during development

## Submitting Changes
1. **Commit to your feature branch** with clear, descriptive messages
2. **Push to your fork**: `git push origin feature-name`
3. **Create a Pull Request** to the main repository
4. **Include description** of changes and testing done

## Code Review Process
- All changes go through Pull Request review
- Automated tests run via GitHub Actions
- ESLint and build checks must pass
- Code review by maintainers before merge

## Branch Guidelines
- **Never commit directly to master**
- **Use descriptive branch names**: `fix-guild-stamina-nan`, `feature-new-widget`
- **Keep PRs focused**: One feature or fix per PR
- **Update documentation** when adding new features

## Version Management
- Version bumps handled by maintainers using `npm run patch` or `npm run minor`
- Git tags created automatically with version numbers (no changelog file)
- Automated build and push to GitHub on version updates