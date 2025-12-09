# Webamp Desktop - AI Coding Agent Instructions

## Project Overview
Webamp Desktop is an Electron-based desktop application that reimplements Winamp 2.9 in HTML5/JS. It wraps the [Webamp](https://github.com/captbaritone/webamp) library to provide native desktop experiences on Windows, macOS, and Linux.

## Architecture

### Main Process (`main.js`)
- **Entry point**: Initializes Electron app, creates BrowserWindow
- **Security model**: Uses preload script (IPC proxy pattern) - `webPreferences.contextIsolation: false` with `nodeIntegration: false`
- **Key features**: 
  - Frameless, transparent window with fixed dimensions
  - Custom file protocol handler for CSP enforcement
  - Conditional debug tools in dev mode via `electron-is-dev`

### Renderer Process (`src/renderer.ts`)
- **Core**: Instantiates Webamp library with skins and visualizer (Butterchurn)
- **Window integration**: Exposes `window.webampPlay/Pause/Next/Previous` for IPC calls
- **Track metadata**: Updates document title and notifies main process on track changes
- **Lifecycle**: Listens to minimize/close events to handle Electron-specific cleanup

### Preload Script (`src/node/preload.js`)
- **Security layer**: Selectively exposes only necessary Electron APIs to renderer
- **API surface**: `minimizeElectronWindow()`, `closeElectronWindow()`, `webampOnTrackDidChange()`
- **Feature handlers**: Called from `webampRendered()` callback
  - Transparency handling
  - Thumbnail integration
  - Taskbar buttons (thumbar)
  - Media keys registration

### Node Modules (`src/node/*.js`)
- **protocol.js**: Custom file protocol handler with CSP headers (prevents unsafe-eval except in dev)
- **transparency.js, thumbar.js, thumbnail.js**: Platform-specific Electron integrations
- **mediaKeys.js**: Registers system media transport controls (Windows/Mac/Linux MPRIS)
- **updates.js**: Electron-updater integration for auto-updates from GitHub releases
- **utilities.js**: Shared utilities (e.g., debounce)

## Build System

### Scripts
| Command | Purpose |
|---------|---------|
| `npm run build` | Copy bundled assets + parcel build for web assets |
| `npm run build:src` | Parcel bundle with source maps disabled, public-url=./ |
| `npm run watch` | Dev mode: Parcel watch with HMR on 127.0.0.1:54439 |
| `npm start` | Build + launch Electron with DevTools undocked |
| `npm run pack:win/mac/linux` | Create platform installers (NSIS on Windows, DMG on Mac, AppImage/deb on Linux) |
| `npm test` | Run Jest with Spectron (e2e tests in `src/__tests__/`) |

### Asset Pipeline
- **Bundled files** (`bundled/`): Pre-built skins (.wsz) and MP3 samples → copied to `dist/`
- **Parcel output**: `src/index.html` + `src/renderer.ts` → `dist/` with relative public URL
- **Electron builder**: Reads from `build.publish.provider: github` config for release uploads

## Key Patterns & Conventions

### IPC Communication
**Pattern**: No Electron IPC channels. Instead, window methods expose Webamp API:
```typescript
// renderer.ts
window.webampPlay = () => webamp.play()

// preload.js
window.minimizeElectronWindow = () => remote.getCurrentWindow().minimize()
```
This avoids the complexity of ipcMain/ipcRenderer event channels.

### Platform-Specific Handling
- **Linux**: Hardware acceleration disabled due to Chromium transparency issues
- **Media keys**: Conditional imports in `mediaKeys.js` for platform-specific APIs
- **Electron APIs**: Always guard with try-catch or feature detection

### Error Handling & Security
- **CSP headers**: Enforced in `protocol.js` with strict defaults + dev-time `unsafe-eval`
- **eval() disabled**: Preload script throws on `window.eval()` calls
- **TypeScript strict mode**: `tsconfig.json` uses strict settings; use `@ts-ignore` sparingly with TODO comments

## Testing

### Test Setup
- **Framework**: Jest + Spectron (e2e)
- **Location**: `src/__tests__/*.spec.ts`
- **Runtime**: Sets `NODE_ENV=test` to enable `window.spectronRequire` for accessing Node APIs
- **Spectron config**: Points to electron binary in node_modules, uses test app in baseDir

### Example Test Pattern
```typescript
const app = new Application({ path: electronBinary, ... })
await app.start()
const count = await app.client.getWindowCount()
```

## Common Tasks

### Adding a Feature Requiring System Integration
1. Add feature handler in `src/node/<feature>.js` (e.g., `notificationCenter.js`)
2. Call it from preload's `window.webampRendered()` callback
3. Expose API to renderer via `window.<featureName>()` in preload
4. Call from renderer when needed

### Updating Dependencies
- **Webamp**: Critical - controls UI/player behavior. Version in `package.json` is pinned (e.g., `1.4.1-beta01`)
- **Electron**: Test on all platforms after major version bumps due to API changes
- **Electron-builder**: Check `build.appId`, `build.copyright`, `build.publish` config alignment

### Platform-Specific Bugs
- **Windows NSIS**: Check `build.win.target` in `package.json`
- **macOS**: Verify `build.mac.category` for App Store compliance
- **Linux**: Likely a transparency issue; reference Chromium bug #854601

## Development Workflow

### Local Testing
```bash
# Recommended: use Node 16 (LTS) to avoid issues with native modules
# Install and use nvm: https://github.com/nvm-sh/nvm
nvm install 16
npm install
npm run watch       # In one terminal for hot reload
npm start           # In another terminal
```

If you don't have `nvm` installed, prefer installing Node 16 via your system package manager or `fnm`/`volta`.

Add a `.nvmrc` with `16` in the repo to make it easy for contributors to pick the right Node version.

### Building Installers
```bash
yarn pack        # All platforms (slow)
# Or individual: yarn pack:win, yarn pack:mac, yarn pack:linux
# Artifacts in ./artifacts/
```

### Debugging
- Dev mode auto-opens DevTools (undocked via `electron-debug`)
- Renderer console logs visible in DevTools
- Main process logs via `electron-log` if added to main.js

## Known Constraints

1. **No auto-update on Linux**: Electron-updater works best on Windows/macOS; Linux auto-updates not fully implemented
2. **Frameless window**: Fixed to screen size; no resizing/moving to maintain skin aspect ratio
3. **CSP strict**: Media-src limited to 'self' and blob:; remote streams need special handling
4. **Transparent rendering**: Can impact performance on Linux; disabled hardware acceleration as workaround
