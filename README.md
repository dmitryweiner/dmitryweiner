# Dmitry Weiner

**Senior Frontend Engineer** · React · TypeScript · AI-native

Frontend engineer with 10+ years building production web applications in **React** and **TypeScript**. At Wix, I helped build the department's core product, shipped in three visual editors. I also created and taught university courses on web and Android development.

**AI-native**: I plan the work, set up the context and tests, and ship with Claude Code agents, reviewing every change. My personal projects are designed and shipped end to end this way, driven by written plans, project instructions (`CLAUDE.md` / `AGENTS.md`), tests and CI.

🌐 **[Project showcase](https://dmitryweiner.github.io/dmitryweiner/)**

## 🛠 Tech stack

| Area | Technologies |
|---|---|
| **AI** | Agentic development, Claude Code, spec- and test-driven development |
| **Frontend** | TypeScript, JavaScript, React, Redux, GraphQL, HTML/CSS, Sass, Bootstrap, PWA (Workbox), Web Workers, i18n/RTL (i18next), functional programming |
| **Graphics & audio** | Three.js, WebGL, Canvas, Web Audio API (AudioWorklet), WebAssembly |
| **Backend** | Node.js, Express.js, Cloudflare Workers, REST API, PostgreSQL, MySQL, MongoDB, Firebase |
| **Mobile & native** | Rust (WASM, UniFFI), Kotlin, Android, Retrofit |
| **Testing & tools** | Vitest, Jest, Playwright, React Testing Library, Vite, Webpack, Git, ESLint, Prettier, GitHub Actions, Jenkins |

## 🚀 Featured projects

### 📦 [Case Constructor](https://github.com/dmitryweiner/case-constructor) · [Live demo](https://dmitryweiner.github.io/case-constructor/)

Builds a 3D-printable enclosure for a PCB and exports STL: pick a case shape and boards from a catalog of 35 (Raspberry Pi, ESP32, Arduino…), cut openings for every connector, choose where the lid goes and how it holds.
The preview and the export share one CSG pipeline: manifold-3d (WASM) in a Web Worker. Four languages including right-to-left Hebrew.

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

## 🧩 More projects

* 🏺 [**ClayForm**](https://github.com/dmitryweiner/clayform) · [Live demo](https://dmitryweiner.github.io/clayform/): parametric CAD for ceramics, pottery and slip-casting molds exported as STL for 3D printing
* 🧠 [**Brain Trainer**](https://github.com/dmitryweiner/brain-trainer) · [Live demo](https://dmitryweiner.github.io/brain-trainer): 12 mini-games for memory, attention and reaction; an offline-first PWA in four languages

## 📚 Teaching *(courses in Russian)*

* [**Web development: React.js and Node.js**](https://github.com/dmitryweiner/web-lectures/blob/main/README.md): frontend and backend development, including Redux and TypeScript ([slides](https://dmitryweiner.github.io/web-lectures/))
* [**Android development with Kotlin**](https://github.com/dmitryweiner/android-lectures/blob/master/README.md)
