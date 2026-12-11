# SceneWireJS

**Motion Engineering Toolkit & CLI for Coding Agents**

[简体中文](README.zh-CN.md) · [Public-source CI](https://github.com/winhok/SceneWireJS/actions/workflows/public-source.yml) · [npm](https://www.npmjs.com/package/@scenewirejs/cli/v/1.3.0) · [v1.3.0 release](https://github.com/winhok/SceneWireJS/releases/tag/v1.3.0) · [Website](https://winhok.github.io/SceneWireJS/) · [MIT](LICENSE)

SceneWire gives coding agents a structured video project they can author and inspect, plus a local editor and CLI. One validated VideoProject combines editable native components, code-authored web compositions and immutable footage. SceneWire handles deterministic timing, validation and rendering.

| DOM information animation                                                                                                        | Three.js visual study                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| ![Compose scene with an editable timeline](assets/readme-dom-6s.png)                                                             | ![Faceted teal geometry with an orbiting ring](assets/readme-three-3s.png)                                                           |
| 6.000 s frame from the [final MP4](apps/website/public/demos/dom.mp4) · [Editable source](examples/agent-adoption/dom/README.md) | 3.000 s frame from the [final MP4](apps/website/public/demos/three.mp4) · [Editable source](examples/agent-adoption/three/README.md) |

## Quick Start

Use Node.js 22.12 or later and FFmpeg/ffprobe. Run these commands from a parent directory where `my-video` does not exist.

```sh
npm exec --yes --package=@scenewirejs/cli@1.3.0 -- scenewire init my-video --yes --skills
cd my-video
npm install --save-exact @scenewirejs/cli@1.3.0
npx --no-install playwright install chromium
npx --no-install scenewire doctor
npx --no-install scenewire render-check project.json
npx --no-install scenewire render project.json --output video.mp4
npx --no-install scenewire final-media-qc video.mp4
```

`init --yes --skills` creates a complete editable VideoProject and installs the seven SceneWire Skills. The dependency and Chromium installations are explicit. The starter renders without manually assembling JSON. Give your coding agent a natural-language brief and start with `.agents/skills/scenewire/SKILL.md`; see [onboarding](docs/onboarding.md) for prerequisites, optional engines and failure recovery.

## Reproduce the demos

The [public examples](examples/agent-adoption/README.md) include complete editable projects, public npm lockfiles and rendered MP4s for DOM, React and Three.js. The [demo manifest](apps/website/public/demos/manifest.json) records the final MP4 hashes and media checks.

From the repository root, run the [replay helper](examples/agent-adoption/replay.mjs) with new output directories outside the repository. It installs the locked dependencies and Chromium, renders the projects and saves media checks and a command log under each output directory's `checks/`.

```sh
node examples/agent-adoption/replay.mjs dom ../dom-replay
node examples/agent-adoption/replay.mjs three ../three-replay
```

From the repository root, regenerate the README PNGs from the tracked final MP4s.

```sh
ffmpeg -y -v error -ss 6 -i apps/website/public/demos/dom.mp4 -frames:v 1 -threads 1 assets/readme-dom-6s.png
ffmpeg -y -v error -ss 3 -i apps/website/public/demos/three.mp4 -frames:v 1 -threads 1 assets/readme-three-3s.png
```

## Core concepts

VideoProject owns scenes, tracks, clips, assets and narration. FrameContext drives arbitrary seeks. Native domain components compile into primitives. Web compositions retain their own code. Semantic patches provide reversible bounded edits.

## CLI

The CLI provides inspect/validate, semantic patching, scaffold/engines, capture/contact-sheet, preview/render, production planning and local media/reference inspection. Run `npx scenewire` for usage. Outputs use new paths to preserve source input.

## Authoring engines

Choose native structured components, DOM/CSS/SVG, React, Pixi or Three according to the scene. All time comes from FrameContext; randomness comes from the seeded initialization contract. See [engine authoring](docs/engine-authoring.md).

## Project model

VideoProject v9 is the canonical JSON format, independent of the editor. Code and binary assets remain separate files. See [project model](docs/project-ir.md) and [semantic editing](docs/patch-editing.md).

## Rendering/security

The browser provider isolates local compositions and restricts resource access. It supports trusted editable visual code with bounded execution; inspect generated code before rendering. Native Canvas and WebCodecs export remain available. See [rendering](docs/rendering.md) and [web compositions](docs/web-compositions.md).

## Packages

19 libraries cover schema/time/runtime, audio/compiler/media, rendering, editing, domains, direction, production and reference inspection. `@scenewirejs/cli` is the command-line package. See [API contract](docs/package-contract.json) and [source builds](docs/npm-distribution.md).

## Documentation

- [Architecture](docs/architecture.md)
- [Project model](docs/project-ir.md)
- [Rendering/security](docs/rendering.md)
- [Web compositions](docs/web-compositions.md)
- [Engine authoring](docs/engine-authoring.md)
- [Semantic editing](docs/patch-editing.md)
- [VideoBench engineering tools and qualification limits](docs/videobench-engineering.md)
- [Packages and source builds](docs/npm-distribution.md)

Build this source with `pnpm install --frozen-lockfile`, `pnpm typecheck`, `pnpm build` and `pnpm package:check`. `pnpm dev` starts the editor with an asset-free starter project. `pnpm package:smoke` validates a clean installed consumer.

## License

SceneWire project code and workflows are [MIT licensed](LICENSE). Dependencies and user-supplied assets retain their own licenses.

See [third-party software notices](THIRD_PARTY_NOTICES.md) for dependency licenses and distribution notices.

## Scope and qualification

SceneWire v1.3.0 ships the **VideoBench Bounded Engineering Toolkit** for production-output evidence capture, deterministic diagnostics, blinded review packets and conservative aggregation. It retains v1.2's verified local incremental production. See [VideoBench engineering tools](docs/videobench-engineering.md) and the [production contract](docs/incremental-production.md).

- Creative Qualification = **NO_GO**
- Formal Holdout = **NOT_CONSUMED**

Engineering verification covers rendering and diagnostics within the documented contracts. Automatic aesthetic improvement and universal quality scoring remain unverified.
