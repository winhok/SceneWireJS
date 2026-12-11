# SceneWireJS

**面向编码智能体的动效工程工具包与 CLI**

[English](README.md) · [公开源码 CI](https://github.com/winhok/SceneWireJS/actions/workflows/public-source.yml) · [npm](https://www.npmjs.com/package/@scenewirejs/cli/v/1.3.0) · [v1.3.0 发布](https://github.com/winhok/SceneWireJS/releases/tag/v1.3.0) · [官网](https://winhok.github.io/SceneWireJS/) · [MIT](LICENSE)

SceneWire 提供本地编辑器、CLI，以及编码智能体可创作和检查的结构化视频项目。可编辑的原生组件、代码编写的 Web 合成和不可变的素材可纳入同一个经过校验的 VideoProject。SceneWire 负责确定性时间控制、校验和渲染。

| DOM 信息动画                                                                                                      | Three.js 视觉示例                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| ![Compose 场景展示可编辑的时间线](assets/readme-dom-6s.png)                                                       | ![带环形轨道的青绿色多面体](assets/readme-three-3s.png)                                                               |
| [最终 MP4](apps/website/public/demos/dom.mp4) 的第 6.000 秒 · [可编辑源码](examples/agent-adoption/dom/README.md) | [最终 MP4](apps/website/public/demos/three.mp4) 的第 3.000 秒 · [可编辑源码](examples/agent-adoption/three/README.md) |

## 快速开始

需要 Node.js 22.12 或更新版本，以及 FFmpeg/ffprobe。请在尚无 `my-video` 子目录的父目录运行以下命令。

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

`init --yes --skills` 会创建完整、可编辑的 VideoProject，并安装七项 SceneWire Skills。按上述步骤安装依赖和 Chromium 后，生成的项目可直接渲染。可以给编码智能体一份自然语言需求，让它从 `.agents/skills/scenewire/SKILL.md` 开始。前置要求、可选引擎和故障恢复请见[上手指南](docs/onboarding.md)。

## 复现演示

[公开示例](examples/agent-adoption/README.md)包含 DOM、React 和 Three.js 的完整可编辑项目、公开 npm 依赖锁文件及渲染后的 MP4。[演示清单](apps/website/public/demos/manifest.json)记录最终 MP4 的哈希和媒体检查结果。

在仓库根目录运行[复现脚本](examples/agent-adoption/replay.mjs)，指定仓库外尚不存在的输出目录。脚本会安装锁定的依赖和 Chromium、渲染项目，并在各输出目录的 `checks/` 下保留媒体检查结果及命令日志。

```sh
node examples/agent-adoption/replay.mjs dom ../dom-replay
node examples/agent-adoption/replay.mjs three ../three-replay
```

在仓库根目录运行以下命令，可从 Git 跟踪的最终 MP4 重新生成 README 使用的 PNG。

```sh
ffmpeg -y -v error -ss 6 -i apps/website/public/demos/dom.mp4 -frames:v 1 -threads 1 assets/readme-dom-6s.png
ffmpeg -y -v error -ss 3 -i apps/website/public/demos/three.mp4 -frames:v 1 -threads 1 assets/readme-three-3s.png
```

## 核心概念

VideoProject 描述场景、轨道、片段、素材和旁白。FrameContext 驱动任意帧的定位。原生领域组件会编译为基础图元，Web 合成保留各自的代码。语义补丁支持范围明确、可逆的编辑。

## CLI

CLI 支持检查与校验、语义补丁、项目与引擎脚手架、截帧与缩略图总览、预览与渲染、生产规划，以及本地媒体和参考素材检查。运行 `npx scenewire` 查看用法。产物会写入新路径，以保留源输入。

## 创作引擎

可按场景选择原生结构化组件、DOM/CSS/SVG、React、Pixi 或 Three.js。时间统一由 FrameContext 提供，随机性遵循带种子的初始化约定。参见[引擎创作指南](docs/engine-authoring.md)。

## 项目模型

VideoProject v9 是独立于编辑器的标准 JSON 格式。代码和二进制素材以独立文件保存。参见[项目模型](docs/project-ir.md)和[语义编辑](docs/patch-editing.md)。

## 渲染与安全

浏览器渲染提供程序隔离本地合成并限制资源访问。它在受限环境中执行可信、可编辑的视觉代码，渲染前应检查生成的代码。也提供原生 Canvas 和 WebCodecs 导出。参见[渲染](docs/rendering.md)和 [Web 合成](docs/web-compositions.md)。

## 软件包

项目包含 19 个库，涵盖模式定义、时间与运行时、音频、编译、媒体、渲染、编辑、领域组件、导演工作流、生产和参考素材检查。`@scenewirejs/cli` 是命令行包。参见 [API 契约](docs/package-contract.json)和[源码构建](docs/npm-distribution.md)。

## 文档

- [架构](docs/architecture.md)
- [项目模型](docs/project-ir.md)
- [渲染与安全](docs/rendering.md)
- [Web 合成](docs/web-compositions.md)
- [引擎创作指南](docs/engine-authoring.md)
- [语义编辑](docs/patch-editing.md)
- [VideoBench 工程工具与资格边界](docs/videobench-engineering.md)
- [软件包与源码构建](docs/npm-distribution.md)

从源码构建时，依次运行 `pnpm install --frozen-lockfile`、`pnpm typecheck`、`pnpm build` 和 `pnpm package:check`。`pnpm dev` 会启动编辑器并加载无需外部素材的入门项目。`pnpm package:smoke` 验证全新安装后的使用流程。

## 许可证

SceneWire 项目代码和工作流采用 [MIT 许可证](LICENSE)。依赖项和用户提供的素材保留各自的许可证。依赖许可与分发说明见[第三方软件声明](THIRD_PARTY_NOTICES.md)。

## 范围与资格状态

SceneWire v1.3.0 提供 **VideoBench Bounded Engineering Toolkit**，用于采集生产输出证据、开展确定性诊断、生成盲审材料及保守汇总。它延续了 v1.2 已验证的本地增量生产能力。参见 [VideoBench 工程工具](docs/videobench-engineering.md)和[生产契约](docs/incremental-production.md)。

- Creative Qualification = **NO_GO**
- Formal Holdout = **NOT_CONSUMED**

工程验证覆盖文档契约内的渲染和诊断。自动提升审美质量与通用质量评分仍未得到验证。
