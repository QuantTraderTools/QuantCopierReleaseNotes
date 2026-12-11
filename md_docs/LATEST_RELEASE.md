## Features

- **Production AI Trade Signal Parser**: Full integration of decoupled AI parser microservice supporting local, cloud, and CLI inferences.
- **Zero-Cost CLI AI Providers**: Added native integration for subscription-based CLI AI clients (`claude`, `agy` Antigravity CLI, `codex`) bypassing token costs and enabling visual trade recognition.
- **Intelligent 3-Tier Fallback Routing**: Robust parser execution falling back seamlessly: Regex Engine -> Local/CLI AI Inference -> Cloud Multimodal LLM (Gemini, OpenAI, OpenRouter).
- **Multimodal Visual Trade Parsing**: Automated OCR and image extraction parsing trading signals directly from chart screenshots, Discord image attachments, and markup annotations.
- **Repeated TP Signal Management**: Added tracking and update recognition for recurring Take Profit announcements and trailing stop adjustments within the same channel sequence.
- **Automated Discord E2E Testing Suite**: Added dedicated Discord live channel integration tests, message simulator, and comprehensive verification reports.
- **AI Signal Engine Setup**: New onboarding step and Home card to choose the parser mode (Hybrid, AI Only, Regex Only), CLI/API provider and model, with a live parser health check and sandbox test.
- **Fixed Lot Sizes**: New onboarding step and Home card to set a fixed lot size per symbol, plus per-symbol pip tolerances for forced market orders.
- **Telegram QR Code Login**: Added QR-based Telegram sign-in to the login page (UI and API sidecar), as an alternative to phone number + OTP. Telegram sign-in is still used to verify your QuantCopier license.
- **Pending Orders and Multilingual Closes**: The AI parser now places Buy/Sell Limit and Stop orders when a signal gives an entry price, understands close/cancel messages in more languages, and scopes a reply-to-close to the original signal.
- **Secure License Checks**: License validation now goes through the checkLicense service; the app no longer embeds database credentials.

## Improvements

- Integrated parent process watchdog monitoring parent PID and guaranteeing zero dangling background microservices upon copier shutdown.
- Standardized product naming and metadata across Windows PE headers and background processes.
- Streamlined virtual environment activation across all build and sidecar generator scripts.
- The AI parser is now bundled with the installer and updated together with the app.
- The EULA must be accepted before any Telegram session is used.
- More reliable AI CLI handling: Claude image input, automatic fallback to the API provider when a CLI run fails, and faster cold starts (25 s CLI timeout).
- Option to disable background auto-updates in Operational Settings.

## Bug Fixes

- Resolved socket binding race conditions during microservice re-initialization.
- Fixed handling of multiline and symbol-delimited channel replies in Discord events.
- Fixed Inno Setup path bindings and installer staging for AI parser binaries.
- Fixed app reopen login flow to automatically proceed to the Home screen once onboarding is complete instead of prompting for login again.
- Optimized MT5 onboarding setup to wait for backend readiness, reuse cached validation data, eliminate duplicate account fetches, and remove false 5-second timeout error popups.
- Deduplicated concurrent backend data fetches and prevented startup redirect loops between login and onboarding.
