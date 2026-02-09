# Troubleshooting

## "Ollama Not Found" Error
The app relies on a background service called "Ollama" to run the AI model.
*   **Windows**: The installer includes this automatically. If you see this error, try reinstalling the app.
*   **macOS/Linux**: The app tries to use your system's Ollama or downloads its own. Ensure you have internet access on the first run.

## Analysis is Slow
*   This AI runs **locally** on your computer's graphics card (GPU) or processor (CPU).
*   It does **not** send data to the cloud.
*   Older computers without a dedicated GPU will be slower (10-30 seconds per response). This is normal privacy-preserving behavior.

## "Windows protected your PC"
See the [[Installation]] guide. This is a standard warning for software from independent developers who haven't purchased an expensive digital certificate. The app is safe and open source.
