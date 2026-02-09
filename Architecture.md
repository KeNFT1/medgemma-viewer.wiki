# Technical Architecture

For developers and contributors.

## Technology Stack
*   **Frontend**: HTML5, CSS3, JavaScript (Vanilla). No frameworks to keep it lightweight.
*   **Runtime**: [Electron](https://www.electronjs.org/).
*   **AI Engine**: [Ollama](https://ollama.com/) running [MedGemma-1.5-4b](https://huggingface.co/unsloth/medgemma-1.5-4b-it-GGUF).
*   **Build System**: `electron-builder` + GitHub Actions.

## How it Works
1.  **Main Process (`main.js`)**:
    *   Manages the window lifecycle.
    *   Spawns/Connects to the local Ollama instance.
    *   Handles "batteries-included" logic (finding the bundled binary).

2.  **Renderer Process (`index.html` + `renderer.js`)**:
    *   Handles UI and user interaction.
    *   Converts DICOM/Images to Base64.
    *   Sends HTTP POST requests directly to `localhost:11434` (Ollama API).
    *   *Security Note*: `OLLAMA_ORIGINS` is set to `*` in the spawned process to allow this local CORS request.

## Build Pipeline
*   **Push to `main`**: Runs tests.
*   **Tag `v*`**: Triggers `release.yml`.
    *   Builds Windows (`.exe` via NSIS).
    *   Builds macOS (`.dmg` and `.zip`).
    *   Uploads artifacts to GitHub Release.
