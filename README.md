# AI Decorator v0.2.0 (ChatGPT import prototype)

This version is designed for the workflow where **ChatGPT creates the plan** and the player pastes it into Geometry Dash. It does not call Gemini or any other AI service.

## Current prototype
- Adds an `IA` button to the level editor UI.
- Opens a paste field for compact JSON.
- Validates JSON syntax, schema version, and the `gdObjects` payload size.
- Passes the native Geometry Dash object serialization to the editor paste routine.

## Important limitations
- Source code only; it has not been compiled against your local Geode SDK in this environment.
- The editor hook, popup API, and `pasteObjectsFromString` signature must be verified against the exact Geode v6.1.0 SDK / GD 2.2091 bindings before release.
- `gdObjects` must contain valid native GD serialized object data. The example is illustrative, not a guaranteed valid decoration.
- This prototype does not inspect selected objects or automatically export the whole level. ChatGPT receives screenshots/context that you send in chat; the mod currently imports the resulting plan.
- The text field is single-line; paste compact/minified JSON.

## Build
1. Install Geode CLI and the Geode SDK matching v6.1.0 / GD 2.2091.
2. Set `GEODE_SDK` to the SDK directory.
3. Run `geode build --platform android --arch arm64` for Android, or `geode build --platform win` for Windows.
4. Install the resulting `.geode` file through Geode.

## ChatGPT workflow
1. Send ChatGPT a screenshot of the selected area or level and describe the style.
2. Ask ChatGPT for a compact JSON plan in `AI Decorator JSON v1` format.
3. In the editor, press `IA`, paste the JSON, and press `Import Objects`.
4. Inspect the result; use Undo if it is not right.
