# Sequence 第三方组件与发行说明

本文件不是 Sequence 的开源许可。各组件的版权和许可归原作者；仅以实际发行包中包含的组件及其许可文本为准。使用平台名称仅为说明兼容性，不代表合作或获得官方背书。

## 随包资料

- Electron、Chromium 及内含组件：见应用目录的 LICENSE、LICENSES.chromium.html。
- Microsoft WebView2 SDK：见 resources/app/apple-runtime/LICENSE.txt。WebView2 浏览器运行时由用户系统提供。
- React、React DOM、Scheduler、dnd-kit、Lucide、Manrope 字体、idb-keyval、music-metadata 等前端依赖：见 notices/ 下附带的原始许可，包括 idb-keyval 的 LICENCE。字体的 SIL Open Font License 仅适用于该字体。
- 更新组件（含 electron-updater）及随包 Node 模块：见对应的 resources/app/updater/node_modules/ 或 resources/app/adapter/node_modules/ 目录内原始声明。
- QQ 音乐 OpenID 互操作示例：如包含，对应的来源、修改与 Apache-2.0 文本见 resources/app/desktop/QQ-NOTICE.txt。这与下列 QQ 社区适配器不是同一组件。
- THIRD_PARTY_COMPONENTS.json 按本次构建的生产依赖清单生成。前端按锁文件保守列举，包含可能只用于类型检查的依赖。实际部署的模块直接引用随包文件。第三方包未附独立许可文件时，清单标注空列表，发行者须另行核实。

## 仅限本地评估的构建

若包中有以下社区组件，本项目的公开发布检查会阻止发行。下列条目不是对外分发许可：

- QQ 社区模块：multiPlatformMusicApi 对应 0fd583b384f5d6477067ff3d29ccedd97fc3a317 的选取文件，详见 adapter/qq/NOTICE.txt。上游元数据标明 MIT，所选提交无独立许可文件；本地记录明确只供个人评估。不得仅删除声明后发布。
- 酷狗社区模块：KuGouMusicApi 1.6.3，Copyright (c) 2023 MakcRe；修改范围与原始许可见 adapter/kugou/NOTICE.md、adapter/kugou/LICENSE。
- 网易云社区模块：NeteaseCloudMusicApi，见 adapter/node_modules/NeteaseCloudMusicApi/LICENSE。个人版本调整了临时文件读取行为。
- 汽水及其他非公开适配：如有，限本地验证。不得随附真实账号、个人证书、音乐内容或服务凭据。

代码许可、平台服务条款、账号权益、品牌素材和音乐内容许可是不同问题。组件清单和自动检查不能替代发行者对上述事项的逐项确认。
