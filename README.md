# Synkrato 构建容器 · 真·构建控制台（Pages 测试版）

在线页面为**真实归档证据回放**（react@19.3.1 + vite@8.4.1，本机实测 install 6s / build 1.04s / dist 244,737 字节）。
浏览器内不真跑；真构建请在本机启动 `server.py` 后从 `http://127.0.0.1:8787/` 打开，点「开始构建（真跑）」调用后端编排器（白名单命令、shell=false、沙箱目录、全程审计）。

- 入口：`index.html`（零外链、零依赖，双击可开）
- 数据：`data/real-evidence.json`（真跑归档证据）、`data/forms.json`（9 形态 / 实测版本）
- 本地真跑程序与源码：见 `build-console-live/`（`server.py` + `gen_index.py`）
