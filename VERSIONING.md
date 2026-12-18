# 版本规范

本仓库是 MoviePilot 插件集合，包含多个独立插件，不设仓库级单一版本号。

- 每个插件的版本以 `plugins.v3/<插件>/version.py` 和 `package.v3.json` 为准，使用 Semantic Versioning。
- 每个插件的发布标签格式为 `<插件名>-vMAJOR.MINOR.PATCH`，例如 `mediawarp-v3.0.0`。
- 更新一个插件时只升该插件的版本，不要求其它插件跟着升版本。
- `mediawarp-patched-v0.2.5` 为历史标签，保留不动。
