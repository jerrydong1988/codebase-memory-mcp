# Codebase Memory 简体中文社区分支

本分支截至 2026-12-03 已同步 [DeusData/codebase-memory-mcp 主线提交 3b2f1f15](https://github.com/DeusData/codebase-memory-mcp/commit/3b2f1f15d2d75965f73461ea2f17121f75b62122)，为 CBM Lens 提供简体中文界面，由社区独立维护。该提交晚于官方正式版 v0.12.1。翻译使用 AI 辅助，结合界面和代码语境校订，未经专业译者复核。

## 当前范围

已覆盖欢迎页、工作区导航、代码浏览与图谱详情、架构地图及其路由/热点/系统结构/行为子页、架构决策、覆盖诊断和本地报告、项目选择、浏览器模型设置，以及系统工作区及其 49 项配置说明。按 22 个功能域维护有类型检查的双语词表，动态数值和路径在翻译后插入。启动时先解析 `ui-lang`，再加载功能词表，语言设置更改后请刷新页面。

源码、文件路径、符号名、项目标识、协议值、原始日志及后台诊断原因保留原文。上游新增或变更的配置说明会回退到原文。翻译覆盖仍需持续核对，尤其是罕见错误状态、后台返回的自由文本和模型生成的回答，不承诺所有内容都已翻译或已完成人工语言审校。

界面沿用后台的 `ui-lang` 设置。中文浏览器在自动模式下即可使用简体中文。也可以在使用本分支构建的程序上执行以下命令，随后刷新页面：

```shell
codebase-memory-mcp config set ui-lang zh
```

要恢复自动选择，请运行 `codebase-memory-mcp config set ui-lang auto`。开发与构建说明见 [前端 README](graph-ui/README.md)。上游安装脚本默认下载官方版本。

## 版本维护

- `main` 跟踪上游主分支，`zh-CN` 在已验证的上游版本或主线提交上维护中文改动。
- 集成上游更新时，先核对新增或变更的界面词条，再验证中英文显示、工作区导航和现有前端测试。发布说明应标注对应的上游版本或提交。
- 反馈翻译问题时，请附上所在页面、当前文案和预期含义。截图中可以遮盖私人项目名和路径。

上游的中文化讨论见 [#553](https://github.com/DeusData/codebase-memory-mcp/issues/553) 和 [#1668](https://github.com/DeusData/codebase-memory-mcp/issues/1668)。

## 许可

上游代码保留 [MIT 许可](LICENSE)。本分支中由 jerrydong1988 持有版权的原创改动（包括简体中文本地化）采用 [MIT + NO CLAUDE（MITNC-1.0）](LICENSE-MITNC)。第三方内容保留原许可。
