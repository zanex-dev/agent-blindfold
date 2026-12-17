# 更新日志 (Changelog)

[English](./CHANGELOG.md) | **简体中文**

**`agent-blindfold`（代号：`Heart-Under-Blade / 刃下心`）** 的所有重要版本演进均记录于此。

本日志格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本 2.0.0](https://semver.org/lang/zh-CN/)。

---

## [Unreleased]

### 变更
- **许可证与署名规范（`LICENSE`）**：仓库许可证切换为 [PolyForm Noncommercial License 1.0.0](./LICENSE)，并统一 `zanex-dev` 规范署名与非商用边界说明。

### 修复
- **跨平台 CI 加固**：修复 macOS 下 `FileStream.Lock` 回退兼容问题，并在 Windows CI 环境下统一 UTF-8 控制台输出。

### 文档
- 重构中英双语 `README.md` / `README_zh.md`，补充白话导读与分层阅读提示。

---

## [1.2.0] - 2026-11-21 — 本机用户级许可库、故障关闭加固与模块化 Python 引擎

### ✨ 新增与架构升级
- **本机用户级私有许可库（`scripts/grant_store.ps1` & `scripts/grant_store.py`）**：
  - 将工程媒体豁免许可从项目目录迁移至当前用户私有目录（`~/.gemini/config/agent-blindfold-grants/`），以工程规范真实路径作为唯一身份标识，内置符号链接/重解析点校验、并发文件锁与原子写入。
  - 签发、续期与撤销许可全程不修改工程文件与 `.git/info/exclude`，天然保持普通仓库、Git 链接工作树（worktree）与子模块（`.git` 文件指针布局）工作区干净。
  - Windows PowerShell 与 Python 双引擎对含中文、空格的同一工程路径完全互认，并严格拒绝将磁盘根目录或空路径作为工程目标。
- **模块化 Unix Python 3.9+ 引擎与运行时探测（`scripts/guard.py`、`scripts/session_start.py`、`scripts/unlock.py`、`scripts/python_runtime.sh`）**：
  - 将原 Unix 内联脚本拆分为结构清晰的 Python 3.9+ 模块与轻量 Bash 入口封装（`guard.sh`、`session_start.sh`、`unlock.sh`）。
  - 按优先级探测已激活的虚拟环境、PATH 上可实际执行的解释器（在 Windows Git Bash 下自动跳过无解释器的 `WindowsApps` 空别名）与 `py -3` 启动器，且确保钩子本体只执行一次。
- **新增 28 项本机许可与宿主集成回归测试（`tests/test_local_grants.py`）**：
  - 全面覆盖本机许可库、忽略旧 `.allow_media`、Git 文件指针工作树、损坏策略暂停签发、宿主定向故障关闭、无损混合钩子安装/卸载及跨引擎互认。

### 🛠️ 修复与加固
- **忽略随仓库附带的旧 `.allow_media` 与损坏策略故障关闭（升级提示）**：
  - 项目内原有的 `.allow_media` 文件现被统一忽略且保留原样，彻底杜绝克隆外部仓库时携带自解锁标记的供应链风险；如需继续保留手工授权，请使用本机控制器（`unlock.ps1` / `unlock.sh` / `blindfold-control.cmd`）重新签发。
  - 全局策略 `~/.gemini/config/agent-blindfold.json` 出现 JSON 语法损坏或非法顶层类型时，自动暂停新许可签发并输出诊断，不再静默回退为自动放行。
- **显式宿主协议绑定与故障关闭拦截（`hooks.json`、`scripts/guard.ps1`、`scripts/guard.sh`、`scripts/guard.py`）**：
  - 安装后的入口显式绑定目标宿主（`-HookHost antigravity|claude` 或 `antigravity|claude`）；遇到空消息、损坏 JSON 或缺失 Python 3.9+ 运行时时，按目标宿主协议返回明确 `deny` 决策与诊断信息，杜绝异常静默放行。
- **无损精准合并与卸载 Claude Code 钩子（`scripts/claude_settings.py`、`install.ps1`、`install.sh`）**：
  - 安装、升级与卸载仅精确匹配 `agent-blindfold` 自身注册的命令，完整保留同组第三方钩子、matcher 与顺序；卸载 Claude 钩子先成功写回宿主配置后再移除脚本，且仅在最后一个宿主卸载完毕后才清理本机许可库与全局策略。
- **统一策略解析与状态诊断（`scripts/unlock.ps1`、`scripts/unlock.py`）**：
  - `-Status` / `--status` 与 `SessionStart` 共用同一套策略解析逻辑，准确展示生效模式、TTL、环境变量覆盖来源，并在存在已忽略的旧 `.allow_media` 文件时作出明确提示。
- **Windows 批读场景性能优化（`scripts/guard.ps1`）**：
  - 在单次守卫进程内复用规范路径与固定控制目录解析结果（绝不跨请求残留），在 100 个 Markdown 文件单次批读基准测试中将总耗时中位数由约 `4.72s` 降至约 `1.10s`（提升约 4.3 倍）。

---

## [1.1.2] - 2026-11-11 — Windows 编译器开关崩溃修复与终端子命令/参数前缀防绕过加固

### 🛠️ 修复与加固
- **修复 Windows PowerShell 5.1（.NET 4.8）下的两类钩子异常崩溃（`scripts/guard.ps1`）**：
  - 修复执行 `csc.exe "/out:C:\..."`、`/target:winexe`、`/win32icon:...`、`msbuild "/p:OutDir=C:\..."` 等带冒号的 Windows 斜杠参数开关时，被误识别为 POSIX 根路径并触发 `Join-Path` `DriveNotFoundException`（`Cannot find drive '/out'`）导致 `PreToolUse` 钩子报错退出的问题。
  - 修复终端正则检索或管道子命令（如 `rg "hero.jpg|banner.png"`）包含 `|`、`<`、`>` 等非路径字符时，触发 `.NET Framework 4.8` `Path.GetExtension` / `GetFileName` 抛出 `Illegal characters in path` 异常的问题。
- **消除带引号 CLI 参数与复合子命令在 Tier 0 沙盒中的误杀（`scripts/guard.ps1` & `scripts/guard.sh`）**：
  - 支持自动剥离引号内的 CLI 参数赋值前缀（如 `"--output=<path>"`、`"/win32icon:<path>"`），并精准区分复合子命令字符串（如 `powershell -Command "Copy-Item <scratch>\a.png <scratch>\b.png"`）与单一路径，避免在挂载未解锁工作区时误拦截 Tier 0 沙盒操作。
- **封堵参数前缀粘连、无双斜杠 `file:` 协议、含空格内嵌路径与动态变量 `cd` 四类绕过漏洞（`scripts/guard.ps1` & `scripts/guard.sh`）**：
  - 修复 `Normalize-LocalPath` 异常回退与内嵌盘符拼接逻辑，并剥离 `curl -F "file=@..."`、`"@..."`、`dd "if=..."` 及 `ffmpeg -i "file:..."`（无 `//` 的 `file:` URI）前缀，彻底阻断外部或私人目录媒体伪装成已解锁工作区相对路径的绕过路径。
  - 支持从引号包裹的子命令中提取含空格的绝对路径媒体文件（如 `cmd /c "certutil -encode C:\Users\...\Downloads\my secret.png out.txt"`）。
  - 将指向未展开动态 Shell 变量的目录切换（如 `d=~/Downloads; cd "$d" && base64 secret.jpg`）标记为不可信基目录，在零干扰普通构建循环（如 `for d in pkg/*; do (cd "$d" && npm test); done`）的前提下封堵动态目录逃逸。

---

## [1.1.1] - 2026-11-11 — 自有工作区沙盒（Tier 0）媒体编辑与切片放行修复

### 🛠️ 修复与加固
- **修复 Tier 0 自有沙盒内的脚本图像编辑与长图切片误杀（`scripts/guard.ps1` & `scripts/guard.sh`）**：
  - 修复在未挂载工作区（`workspacePaths` 为空）或处于只读聊天工作区时，使用内联脚本（`PIL`/`Pillow`、`cv2`、`ffmpeg`、`magick`）处理当前会话 `brain/<当前会话ID>/`（含本会话 `.user_uploaded/` 与 `scratch/`）或 `scratch/<子项目>/` 内的媒体并输出相对/模板文件名（如 `slice_{idx}.png`）被误判为外部文件拦截的问题。
  - 新增终端目录切换感知（`cd`、`chdir`、`pushd`、`Set-Location`、`Push-Location`、`sl`）：支持切入 Tier 0 工程沙盒或已解锁工作区后直接用相对路径编辑处理媒体素材，同时物理封堵从已解锁工作区执行 `cd ~/Downloads && base64 ...` 跨目录逃逸的漏洞。
  - 修正未加引号命令行 Token 正则（排除 `=` 与 `,`），彻底解决 `--output=<path>` 等参数前缀粘连导致的路径误判。
- **同步明确规则与开局提示文案（`rules/AGENTS.md`、`session_start.ps1`、`session_start.sh`）**：
  - 明确声明在 Tier 0 自有沙盒与持有有效 `.allow_media` 通行证的工程工作区内，完全允许对自有媒体执行读写、生成及脚本裁剪/切片/合成编辑；防绕过禁令仅针对被锁定的私人目录、外部目录及跨会话附件。

---

## [1.1.0] - 2026-11-11 — 智能工程沙盒自动豁免与限时/永久通行证

> 本次更新源自真实前端/SVG 与 Playwright 视觉调试中的实战“捉虫”（Dogfooding）：在彻底消除前端工程误拦截的同时，封堵了 AI 智能体“自签发通行证”的提权绕过路径。

### ✨ 新增与升级
- **第零级（Tier 0）前端与工程沙盒原生自动豁免（`scripts/guard.ps1` & `scripts/guard.sh`）**：
  - 原生自动放行 Antigravity 官方项目沙盒（`~/.gemini/antigravity/scratch/<子项目>/...`）、当前活跃会话专属产物目录（`brain/<当前会话ID>/...`，同时严密物理阻断跨窗口读取其他会话 `brain/<其他ID>/` 的媒体与附件）、工程工作区内的 Playwright 前端视觉自检截图目录（`<workspace>/.playwright-mcp/`）以及非私人禁区内的 `.svg` 纯文本矢量代码——即使未挂载 Active Workspace，新建前端或 SVG 项目也畅通无阻。
- **`SessionStart` 会话开局自动下发豁免机制（`scripts/session_start.ps1` & `scripts/session_start.sh`）**：
  - 工作开始时自动读取全局策略 `~/.gemini/config/agent-blindfold.json`，支持为独立工程工作区自动签发**限时（`timed`，默认 `2h` TTL）**或**永久（`permanent`）**的 `.allow_media` v2 通行证（也可设为 `off` 纯手动授权）。
  - 智能识别并跳过私人禁区（`Pictures`、`Downloads` 根目录、`$HOME` 祖先目录等）以及纯日常闲聊/只读工作区（如 `chat` 目录或 `AGENTS.md` 声明为只读模式的目录），绝不污染只读目录。
  - 自动将 `.allow_media` 追加至 `<workspace>/.git/info/exclude`，无需改动仓库 `.gitignore` 即可保持 `git status` 干净。
- **`.allow_media` v2 结构化通行证与到期自动销毁**：
  - 支持结构化 JSON 通行证（`{"mode": "timed", "expires_at": ...}` 与 `{"mode": "permanent"}`）、纯文本简写（`permanent`、`30m`、`2h`、`1d`），并向后兼容旧版空文件（默认赋予 `2h` 安全限时 TTL），限时到期后拦截时自动清理失效文件。
- **跨平台通行证控制器与 Windows 一键面板（`scripts/unlock.ps1`、`scripts/unlock.sh`、`blindfold-control.cmd`）**：
  - 提供命令行工具与交互式控制台菜单，支持一键签发限时/永久通行证、立即上锁收回（`-Lock` / `--lock`）、查看剩余时间状态（`-Status` / `--status`）以及切换全局开局默认策略（`-GlobalAutoGrant` / `--global-auto-grant`）。
- **防自解锁护盾（Anti-Tamper Guard）与多跳软链加固**：
  - 全面拦截 AI 智能体通过 `write_file` / `edit_file` / `Write` / `Edit` / `MultiEdit` / `NotebookEdit`、MCP 工具或终端命令（含 `git log > .allow_media` 重定向与无后缀脚本调用）自行创建、修改、伪造 `.allow_media`、`agent-blindfold.json` 或篡改已安装的插件钩子，严禁 Agent 私自调用 `unlock` 解锁脚本。
  - 新增最多 16 跳 Windows 目录联接（`ReparsePoint` / Junction）真实路径追踪，封堵 `generate_image` `ImagePaths` 数组泄露及 `cp`/`mv` 跨层复制到沙盒的跳板绕过。
- **全量跨平台自动化回归测试套件扩展（`tests/run_tests.py`）**：
  - 扩展至 25 组多场景端到端测试，全面覆盖 Windows PowerShell 与 Bash + Python 3 双引擎及 `install.ps1` / `install.sh` 隔离沙盒安装与卸载。

---

## [1.0.0] - 2026-11-10 — 项目代号：`Heart-Under-Blade (刃下心)`

### ✨ 初始发布特性
- **双宿主协议物理防火墙引擎（`scripts/guard.ps1` & `scripts/guard.sh`）**：
  - 原生支持 **Google Antigravity**（`toolCall` / `workspacePaths`）与 **Claude Code**（`tool_name` / `tool_input` / `cwd` 空 `stdout` 零权限劫持中立透传）。
  - Windows PowerShell 5.1+ 底层直写无 BOM UTF-8 字节流，彻底消除 `cmd /c` 额外反斜杠转义问题。
- **智能三级目录物理隔离**：
  - **第一级（核心私人禁区）**：`Pictures`、`Videos`、`Music`、`AppData` 永久物理焊死；直接访问或直接作为根目录打开的 `Desktop`、`Downloads`、`Documents` 同样严格锁死。
  - **第二级（外部目录隔离）**：拦截当前独立项目工作区以外的一切本地媒体读取。
  - **第三级（独立工作区默认隔离与子项目兼容）**：智能兼容克隆在 `~/Downloads/<repo>` 下的子工程，默认隔离二进制媒体并放行工作区内 `.svg` 矢量图标。
- **终端与 MCP 穿透防绕过**：
  - 拦截针对私人目录的终端枚举及未授权时的 `base64`、`certutil`、`PIL`、`cv2`、`ffmpeg`、`magick` 转码偷看行为，无感放行安全 `git` 操作。
  - 穿透解析 `call_mcp_tool` 嵌套参数、解码 `file://` URI、拦截 `../` 路径穿越并解析符号链接。
- **软硬双层原生插件与无损幂等安装器（`install.ps1` & `install.sh`）**：
  - 结合 `rules/AGENTS.md` 提示词软纪律与 `PreToolUse` 物理拦截，提供自动备份的无损安装与一键干净卸载，内置跨平台 CI 矩阵测试。
