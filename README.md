# Story & Heart
Static browser-only romantic writing assistant. No OpenAI, backend, API key or paid API.

## Installation
1. Extract the ZIP. Create a GitHub repository and upload index.html, style.css and app.js to its root. Do not upload personal data.
2. In repository Settings > Pages, choose Deploy from a branch, main, / (root), then Save. Open the HTTPS URL GitHub provides. GitHub Pages is static hosting, not an application backend.
3. Use a recent WebGPU-capable browser (desktop Chrome or Edge recommended). Choose the smaller model and click Load model. Internet is required for the CDN and initial model download (potentially several GB). Allow time and storage.
4. Save preferences, optionally research a public topic, choose a format and generate. Review/edit before copying. Saved drafts and preferences stay in IndexedDB for that browser origin; clearing browser data deletes them.

Opening index.html directly via file:// is not a supported installation because browser module and security restrictions vary. No local server is required when using HTTPS static hosting. Android WebGPU support and available memory vary; desktop is recommended. Voice depends on browser/OS voices and may use a network voice. Research is limited to Wikipedia's public CORS-enabled API, not arbitrary web or Reddit crawling. Search terms go to Wikipedia; model downloads go to third-party hosting. No private preferences are included in search requests. Model outputs are not guaranteed accurate or suitable. No automatic sending. Model caches are managed by the browser/WebLLM, and the delete button does not clear downloaded model caches. This is not an offline-installable PWA; internet may be needed on reload for the CDN. Runtime integration has not been tested on actual WebGPU hardware. If model loading fails, check WebGPU, storage, internet and the model identifier in the pinned WebLLM release.

## Version 1.1
Adds saved affectionate phrases, romantic intensity, non-graphic adult romance and consensual adult power-exchange formats, and optional continuation of the current draft. Explicit sexual content and sexualized age-play are not supported.

## Version 1.2
Select Flirty Chat under Create. Optionally paste an incoming message, choose a reply style, and generate an editable non-graphic reply or opener. Incoming text is not automatically saved or sent to research services. Reddit integration is not included.

## Version 1.3 weekly calendar
Automatic local weekday or manual selection. Enable or disable weekly themes. Green allows mutually welcome interaction, yellow requests a gentle check-in, red blocks generation. Changing to yellow or red interrupts active generation. Sunday is adapted to non-graphic intimacy. No Reddit integration added. Live WebGPU execution is untested.
