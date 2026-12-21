# Dmitry Weiner

**Senior Frontend Engineer** · React · TypeScript · AI-native

Frontend engineer with 10+ years building production web applications in **React** and **TypeScript**. At Wix, I helped build the department's core product, shipped in three visual editors. I also created and taught university courses on web and Android development.

**AI-native**: I plan the work, set up the context and tests, and ship with Claude Code agents, reviewing every change. My personal projects are designed and shipped end to end this way, driven by written plans, project instructions (`CLAUDE.md` / `AGENTS.md`), tests and CI.

🌐 **[Project showcase](https://dmitryweiner.github.io/)**

## 🛠 Tech stack

| Area | Technologies |
|---|---|
| **AI** | Agentic development, Claude Code, spec- and test-driven development |
| **Frontend** | TypeScript, JavaScript, React, Redux, GraphQL, HTML/CSS, Sass, Bootstrap, PWA (Workbox), Web Workers, i18n/RTL (i18next), functional programming |
| **Graphics & audio** | Three.js, WebGL, Canvas, CSG (manifold-3d), Web Audio API (AudioWorklet), DSP (FFT), WebAssembly |
| **Backend** | Node.js, Express.js, Cloudflare Workers, REST API, PostgreSQL, MySQL, MongoDB, SQLite, Firebase |
| **Mobile & native** | Rust (WASM, UniFFI, ratatui), Kotlin, Android, Retrofit, RTL-SDR |
| **Testing & tools** | Vitest, Jest, Playwright, React Testing Library, Vite, Webpack, Git, ESLint, Prettier, GitHub Actions, Jenkins |

## 🚀 Featured projects

### 🖨️ 3D-printing tools

Six browser apps that turn parameters into STL files ready for the slicer. They share [**maker-kit**](https://github.com/dmitryweiner/maker-kit), a source-only TypeScript package: the controls panel, undo, presets, storage, the Three.js view, CSG on manifold-3d (WASM) in a Web Worker, STL export and the Playwright smoke harness. A fix is made once in the kit, and every app moves to its new tag.

| Project | What it makes |
|---|---|
| [Case Constructor](https://github.com/dmitryweiner/case-constructor) · [Live demo](https://dmitryweiner.github.io/case-constructor/) | An enclosure for a PCB: 35 boards in the catalog (Raspberry Pi, ESP32, Arduino…), openings for every connector, a lid on any face held by snaps, screws or magnets. Four languages including right-to-left Hebrew |
| [ClayForm](https://github.com/dmitryweiner/clayform) · [Live demo](https://dmitryweiner.github.io/clayform/) | Parametric CAD for ceramics: pottery and slip-casting molds from real dimensions, with relief and roller-stamp patterns |
| [Cast Builder](https://github.com/dmitryweiner/cast-builder) · [Live demo](https://dmitryweiner.github.io/cast-builder/) | Slip-casting tooling from a ready STL: the master grown by the slip's shrinkage, silicone pour boxes for a plaster mold, slump and press molds |
| [Plate Builder](https://github.com/dmitryweiner/plate-builder) · [Live demo](https://dmitryweiner.github.io/plate-builder/) | A flat plate (a door sign, a keychain, a pet tag, a medal) from images turned into relief, texts and holes |
| [MathSculpt](https://github.com/dmitryweiner/mathsculpt) · [Live demo](https://dmitryweiner.github.io/mathsculpt/) | Vases, bowls and tori from a stack of displacement formulas: spherical harmonics, noise, TPMS fields, the superformula |
| [maker-kit](https://github.com/dmitryweiner/maker-kit) · [Showcase](https://dmitryweiner.github.io/maker-kit/) | The shared kit; its showcase shows every component in every state |

`TypeScript` `Three.js` `manifold-3d (WASM)` `Web Workers` `Vite` `Vitest` `Playwright`

### 🛰️ [Space Radar](https://github.com/dmitryweiner/space-radar) · [Live demo](https://dmitryweiner.github.io/space-radar/)

A live space dashboard: satellites, space weather, earthquakes, asteroid flybys and the Solar System in one interactive 3D scene, from 20+ public data sources (NASA, NOAA, JPL, USGS).
Satellite orbits are propagated in the browser (SGP4); the backend is a caching API proxy on Cloudflare Workers + KV, shared by every visitor, with API keys kept as secrets.

`React` `TypeScript` `Three.js` `satellite.js` `Cloudflare Workers` `Vite` `Vitest` `Playwright`

### 🎨 Synesthesia

A generative audio-visual system: sound and image are produced together from a single point in a ~500-parameter space, and the user steers the search with like/dislike feedback. One Rust core runs everywhere: WebAssembly on the web, UniFFI on Android (Kotlin), native in the terminal.

| Repository | Description | Stack |
|---|---|---|
| [synesthesia](https://github.com/dmitryweiner/synesthesia) · [Live demo](https://dmitryweiner.github.io/synesthesia/) | Web application: real-time audio synthesis and a GPU reaction-diffusion visualisation | TypeScript, Rust core in WASM, Web Audio (AudioWorklet), WebGL2, Web Workers, Vite |
| [synesthesia-core](https://github.com/dmitryweiner/synesthesia-core) | Shared engine and specification: sound generators, effects, modulation, search | Rust, WebAssembly (wasm-bindgen), UniFFI |
| [synesthesia-android](https://github.com/dmitryweiner/synesthesia-android) · [APK](https://github.com/dmitryweiner/synesthesia-android/releases/latest) | Android application with background playback | Kotlin, OpenGL ES, Rust |
| [synesthesia-rust](https://github.com/dmitryweiner/synesthesia-rust) | Native terminal application | Rust |

### 📡 [SDR Viewer](https://github.com/dmitryweiner/sdr-viewer) · [Debian packages](https://github.com/dmitryweiner/sdr-viewer/releases/latest)

A terminal app for the ClockworkPi uConsole with an RTL-SDR receiver: it watches the air and shows when, where and how often something was transmitted. A spectrum and waterfall, a strip of every channel found with its period, a log of detected signals in SQLite with alerts on the user's rules, a novelty detector and a panorama wider than the receiver's band.
Decoders for aircraft (ADS-B, its own decoder), ships, pagers, APRS, ISM sensors and broadcast RDS; Meshtastic nodes on one time axis. Packaged for amd64 and arm64.

`Rust` `ratatui` `rustfft` `RTL-SDR` `SQLite` `protobuf`

## 🧩 More projects

* 🧠 [**Brain Trainer**](https://github.com/dmitryweiner/brain-trainer) · [Live demo](https://dmitryweiner.github.io/brain-trainer): 12 mini-games for memory, attention and reaction; an offline-first PWA in four languages
* 🔤 **Hebrew for Russian speakers** *(interface in Russian)*: offline-first PWAs
  * [**Hebrew Dictionary**](https://github.com/dmitryweiner/hebrew-dictionary) · [Live demo](https://dmitryweiner.github.io/hebrew-dictionary/): the 10 000 most frequent words of film and series subtitles, with nikud, forms, roots and examples; search by any form, by root or by sound
  * [**Hebrew Verbs**](https://github.com/dmitryweiner/hebrew-verbs) · [Live demo](https://dmitryweiner.github.io/hebrew-verbs/): the 2 000 most frequent verbs through the present, past and future; nine games with spaced practice
  * [**Misparim**](https://github.com/dmitryweiner/misparim) · [Live demo](https://dmitryweiner.github.io/misparim/): numbers from 1 to 999 both ways, and telling the time from a clock face
  * [**Alef-bet**](https://github.com/dmitryweiner/alef-bet) · [Live demo](https://dmitryweiner.github.io/alef-bet/): the printed and handwritten letters in short games

## 📚 Teaching *(courses in Russian)*

* [**Web development: React.js and Node.js**](https://github.com/dmitryweiner/web-lectures/blob/main/README.md): frontend and backend development, including Redux and TypeScript ([slides](https://dmitryweiner.github.io/web-lectures/))
* [**Android development with Kotlin**](https://github.com/dmitryweiner/android-lectures/blob/master/README.md)
