# SC-ROI-Forge

**给 OCR / 视觉辅助软件用的 ROI 设计工具**：在游戏或应用截图上自己画兴趣区（Region of Interest），标定标签与颜色，再导出下游程序可直接消费的 **JSON**（以及 CSV / Excel / 标注图打包）。

它解决的问题很具体：做 HUD 识别、库存 OCR、overlay 叠加时，坐标框往往要反复试、很难跨分辨率复用。SC-ROI-Forge 让你在画面上把框画准，一次导出标准化标定包，供自己的 OCR / 检测 / overlay 管线使用——**只处理屏幕像素，不碰游戏内存**。

典型场景示意（以 Star Citizen 库存界面为例）：

<p align="center">
  <img src="docs/assets/hud-screenshot-example.jpg" alt="示例 HUD / 库存截图" width="720" />
</p>

<p align="center"><em>导入截图后，在画布上框选需要识别的区域</em></p>

<p align="center">
  <img src="docs/assets/roi-annotated-example.jpg" alt="标定后的 ROI 标注示例" width="720" />
</p>

<p align="center"><em>为每个 ROI 命名（如 <code>bag</code>、<code>item_1</code>、<code>text_1</code>、<code>cell_count</code>），颜色便于区分重叠区域</em></p>

导出结果是标准 JSON：含画幅、`norm`（0..1 归一化坐标）以及按 **1K / 2K / 4K** 换算好的像素框，例如：

<p align="center">
  <img src="docs/assets/export-json-example.png" alt="导出 JSON 示例" width="560" />
</p>

要点：`norm` 是真源；换分辨率时按同一画幅等比例放大，布局不混用不同宽高比。

本项目从 Star Citizen HUD Overlay 实践中获得启发，同样适用于其它需要「截图 → 标定 → 导出坐标」的纯视觉工作流。

## 合规边界（重要）

本项目**仅服务于基于屏幕画面的视觉方案**（截图 / 粘贴 / 等价的屏幕像素捕获上的 OCR、ROI 裁剪、检测与 overlay 标定）。

**允许（in scope）：**

- 用户提供的图像（打开文件、剪贴板粘贴；不含读取游戏进程）
- 在像素上运行的 OCR / 模板匹配 / 检测辅助
- 可选云端视觉 LLM：接收截图并返回**可编辑**的 ROI 草稿
- Konva 画布编辑与 JSON 导入 / 导出

**不涉及、也不支持（out of scope）：**

- 读取游戏进程内存或内部数据结构
- 内存注入、DLL 注入、钩子（hook）或进程篡改
- 逆向工程游戏客户端以获取未公开数据
- 任何绕过官方客户端、修改游戏文件或干扰反作弊机制的做法

所有输入均为**图像 / 视频帧**；所有输出均为标定与可视化产物。导出的标准包中 `compliance` 字段固定为 `"vision_only"`。

## 能做什么

- 导入 / 粘贴截图，在画布上**自己设计** ROI（移动、缩放、标签、分类、颜色）
- **锁定画幅比例**（16:9 / 16:10 / 21:9 等）：可自动识别或手动指定；不同比例布局不可混用
- 同一画幅下导出 **1K / 2K / 4K** 等比例像素坐标（布局不变，只变分辨率）
- 可选云端视觉 AI 粗标，再人工精修；无 Key 也可全程手动画框
- 一键导出 ZIP：`calibration.json` + CSV / Excel + 带框标注图，方便接到 OCR 或其它视觉辅助软件

**文档：**

- 设计规格：[`docs/superpowers/specs/2026-11-13-sc-roi-forge-design.md`](docs/superpowers/specs/2026-11-13-sc-roi-forge-design.md)
- MVP 实施计划：[`docs/superpowers/plans/2026-11-13-sc-roi-forge-mvp.md`](docs/superpowers/plans/2026-11-13-sc-roi-forge-mvp.md)

## 画幅锁定与 1K / 2K / 4K 比例公式

每个标定工程**固定一个** `aspect_ratio`（如 `16:9`、`21:9`）。`norm`（0..1）是该画幅下的唯一真源；导出时按档位重算像素框。

| 档位 | 高度（px） | 16:9 参考尺寸 |
|------|------------|---------------|
| 1K   | 1080       | 1920×1080     |
| 2K   | 1440       | 2560×1440     |
| 4K   | 2160       | 3840×2160     |

对锁定比例 `A:B`（`r = A/B`）：

```text
height_1k = 1080, height_2k = 1440, height_4k = 2160
width_tier = round(height_tier * r)
px[tier] = round(norm * dimension)  # 导入时亦由 norm 重算，不信赖陈旧 px
```

同画幅下档位之间为均匀缩放（例如 2K/1K = 4/3，4K/1K = 2）。示例：`21:9` → 1K 2520×1080，2K 3360×1440，4K 5040×2160。

共享实现：`packages/schema`（TypeScript）；API 侧镜像：`apps/api/src/sc_roi_api/geometry.py`。

## 可选 AI（LangGraph）

- 后端使用轻量 **LangGraph** `StateGraph`（`reason` ↔ 工具循环），端点 `POST /v1/agent/suggest-rois`。
- 需要用户自备 **OpenAI 兼容** API Key（请求头 `X-API-Key` 或环境变量 `SC_ROI_LLM_API_KEY`）；`SC_ROI_LLM_BASE_URL`、`SC_ROI_LLM_MODEL` 见 [`.env.example`](.env.example)。
- 设置 `SC_ROI_AGENT_ENABLED=0`（或 `false`）可完全关闭 Agent；**无 Key / 关闭开关时仍可手动画框并导出**。

## 快速开始（免手动装开发环境）

**Windows：** 解压发布的 `SC-ROI-Forge-windows.zip` → 双击 `安装并启动.bat`（首次会检查 WebView2，并可建桌面快捷方式）→ 之后点 EXE / `启动.bat` 即可。不需要 Node / Python / Rust。

用户包脚本模板在 [`deploy/windows/`](deploy/windows/)。维护者在 Windows 上构建 EXE + API 侧车后，运行 [`scripts/pack-windows-user-zip.ps1`](scripts/pack-windows-user-zip.ps1) 打 ZIP。说明见 [`apps/desktop/README.md`](apps/desktop/README.md)。

**macOS / Linux：** 用简单脚本启动（无需 `.app` 安装器）：

```bash
chmod +x deploy/unix/start.sh
./deploy/unix/start.sh
```

（有打包好的二进制就起二进制；在本仓库开发时会尝试用 `apps/api` 的 `.venv` 起 API，并打开浏览器。）

## 安装与开发

**前置：** Node.js 20+、Python 3.11+、（可选）Rust + Docker。

### 1. 安装前端工作区依赖

在仓库根目录：

```bash
npm install
```

### 2. Schema 单元测试（画幅 + 导出数学）

```bash
npm test --workspace @sc-roi/schema
```

### 3. API（FastAPI + Uvicorn）

```bash
cd apps/api
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
# 本地开发可关闭 Agent：export SC_ROI_AGENT_ENABLED=0
uvicorn sc_roi_api.main:app --host 127.0.0.1 --port 8000 --reload
```

API 测试：

```bash
cd apps/api && source .venv/bin/activate && pytest
```

健康检查：`GET http://127.0.0.1:8000/health`

### 4. Web 工作台（Vite + React + Konva）

```bash
cd apps/web
npm install
npm run dev
```

开发服务器将 `/health` 与 `/v1` 代理到 `127.0.0.1:8000`（见 `apps/web/vite.config.ts`）。请先启动 API。

### 5. Docker Compose（浏览器访问）

```bash
docker compose -f deploy/docker/compose.yml up --build
```

- API：`http://localhost:8000`
- 静态 Web：`http://localhost:8080`

Compose 默认 `SC_ROI_AGENT_ENABLED=1`；生产或离线标定可在 `deploy/docker/compose.yml` 中改为 `0`。

### 6. 桌面壳（Tauri 2，Windows 为主）

Tauri 加载与浏览器相同的 SPA；API 默认 `http://127.0.0.1:8000`。侧车脚本、打包与 EXE 说明见 [`apps/desktop/README.md`](apps/desktop/README.md)。

## 仓库结构（摘要）

```text
packages/schema   # 共享画幅 / 导出 JSON 逻辑（TS）
apps/web          # React + Konva 标定 UI
apps/api          # FastAPI、export-preview、可选 Agent、PyInstaller 规格
apps/desktop      # Tauri 2 壳 + API sidecar
deploy/windows    # 玩家用 bat + 说明
deploy/unix       # macOS/Linux start.sh
deploy/docker     # Compose + Dockerfile
scripts/          # 打 Windows 用户 ZIP 等
docs/             # 设计规格与计划
```

## 背景

Star Citizen 的座舱与 HUD 信息密度高、布局随模式变化。SC-ROI-Forge 将「标定」独立成工具链环节：先把 ROI 画清楚、对得准，再服务上层纯视觉处理，而不触碰游戏内部数据。

## 状态

MVP 骨架已就位：共享 schema、Web 画布、API 导出预览与可选 Agent、Docker 与 Tauri 壳；功能与文档随迭代继续完善。

## License

[MIT](LICENSE) © 2026 Frank Xiong
