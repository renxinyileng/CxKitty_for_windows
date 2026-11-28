# CxKitty_for_windows

在 Windows 上快捷地使用 CxKitty，原项目 <https://github.com/SocialSisterYi/CxKitty>

程序以命令行 / TUI 方式运行，不启动浏览器、不渲染网页，目的是减少不必要的性能开销。

Python 运行时不再随仓库分发，改为由安装脚本按需下载：脚本会去 python.org 探测
3.14 系列中**最新的、且提供 Windows 嵌入式发行版的补丁版本**，下载后自动装好 pip 和全部依赖。
依赖按仓库中的 `app/requirements.txt` 锁定版本安装; 更新项目后, 启动检查会发现
旧版依赖并同步到本次经过验证的版本。已安装的 Python 解释器需要用 `-Force` 重装才能更新。

## Windows

### 方法一：下载 zip

1. 点击右上角的 Code → Download ZIP
2. 解压后打开文件夹
3. 双击 `启动.bat`

首次运行会自动下载 Python 运行时并安装依赖（需要联网，视网速约几分钟），之后再运行就直接启动了。
以后每次启动都会先自检一遍环境，运行时被删、依赖装到一半或版本与清单不一致时会自动补装或升级，
不需要你手工去跑安装脚本。

Windows 端**只使用便携（嵌入式）Python**：解释器和依赖全部装在仓库里的 `runtime\`，
不读取、也不改动系统里已装的 Python；不想要了直接删掉 `runtime\` 整个目录即可。

`启动.bat` 是个菜单，直接回车即为启动程序：

```
[1] 启动程序
[2] 配置编辑器 (改 app\config.yml: 题库、大模型答题等)
[3] 环境自检 (离线冒烟测试, 不访问超星接口)
[4] 重装运行时与依赖
[0] 退出
```

`[2]` 打开的是控制台里的可视化配置编辑器（也就是 `main.py --config`），可以逐项修改任务开关、
搜索器调度策略，以及增删题库 / 大模型答题器；保存时保留 `config.yml` 里的全部注释，
并自动备份为 `config.yml.bak`。程序退出后会回到该菜单，改完配置可以直接再启动。

### 方法二：使用 git

```bash
git clone https://github.com/renxinyileng/CxKitty_for_windows.git
cd CxKitty_for_windows
# 双击 启动.bat
```

### 单独准备环境

不想直接启动、只想先把环境装好，可以双击 `scripts\setup-windows.bat`，或在 PowerShell 里：

```powershell
.\scripts\setup-windows.ps1                              # 默认: 最新的 3.14.x + 清华源
.\scripts\setup-windows.ps1 -IndexUrl https://pypi.org/simple   # 换官方源
.\scripts\setup-windows.ps1 -PythonSeries 3.13           # 换 Python 系列
.\scripts\setup-windows.ps1 -Force                       # 重新下载并覆盖安装
```

装好的运行时在 `runtime\`，可以随时删掉重装。

## Linux / macOS

python.org 只为 Windows 提供嵌入式发行版，所以这两个平台改为使用系统上的 Python
建立 `.venv`（优先挑 3.14，找不到合适版本且装了 [uv](https://github.com/astral-sh/uv)
时会用 uv 自动下载一份）。

```bash
./scripts/setup-linux.sh     # Linux
./scripts/setup-macos.sh     # macOS

# 可选参数与 Windows 版一致
./scripts/setup-linux.sh --index-url https://pypi.org/simple
./scripts/setup-linux.sh --force
```

运行（`启动.sh` 是 `启动.bat` 的对应物，菜单一样）：

```bash
./启动.sh                                  # 菜单: 启动 / 配置编辑器 / 环境自检
cd app && ../.venv/bin/python main.py      # 或者直接跑
```

**这两个平台不会自动装 Python**：python.org 只为 Windows 提供免安装的嵌入式发行版，
Linux/macOS 上装解释器要动系统（包管理器 / pyenv / uv），装什么、装到哪该由你决定。
所以 `启动.sh` 检测到没有 `.venv`、依赖不全或版本不符时只会提示你去跑 `scripts/setup-linux.sh`
（macOS 上是 `setup-macos.sh`），不会擅自安装。

也可以用 Docker（镜像基于 `python:3.14`，Linux 下装的是 headless 版 OpenCV，无需额外 GUI 系统库）：

```bash
docker build --tag cx-kitty app/
```

完整的容器运行参数（目录映射、日志大小限制等）见 [`app/README.md`](app/README.md) 的 Build 一节。

## 需要修改的配置

配置文件是 `app/config.yml`，题库搜索器、大模型答题器等设置都在里面，具体说明见
[`app/README.md`](app/README.md)。

不想手写 YAML 就用配置编辑器：`启动.bat` 选 `[2]`，或

```bash
cd app && ../.venv/bin/python main.py --config   # Linux/macOS
```

自动答题除了各类题库后端，现在也支持**大模型在线答题**（OpenAI 兼容接口，内置 DeepSeek、
Kimi、通义千问、智谱、硅基流动、Gemini、火山方舟、本地 Ollama 等预设）。默认策略是
**题库优先**：题库查得到就不请求 AI，查不到才交给 AI，多个 AI 的作答会交叉对比取共识。

## 目录结构

```
├── 启动.bat            Windows 一键启动菜单 (环境缺失会自动安装/补装)
├── 启动.sh             Linux/macOS 启动菜单 (环境缺失只提示, 不自动装)
├── scripts/            各系统的环境准备脚本
│   ├── setup-windows.ps1 / .bat
│   ├── setup-linux.sh
│   ├── setup-macos.sh
│   └── check_env.py    环境完整性检查 (启动器与安装脚本共用)
├── app/                CxKitty 程序本体 (main.py / config.yml / cxapi / resolver ...)
├── runtime/            Windows 嵌入式 Python, 由脚本生成, 不入库
└── .venv/              Linux/macOS 虚拟环境, 由脚本生成, 不入库
```

## 支持的 Python 版本

`>= 3.12, < 3.15`（默认 3.14）。3.10 已于 2026 年 10 月结束安全支持，3.11 已进入纯安全维护阶段且
`numpy 2.5+` 不再支持 3.11、`soupsieve 4.x` 要求 `>= 3.11.5`；同时 `onnxruntime 1.32` 最高提供
`cp314` wheel，因此当前锁定 `>= 3.12, < 3.15` 并默认使用 Python 3.14。

## 依赖安全更新

2026-11-28 的更新将 `pyproject.toml` 升级至 PEP 621 / PEP 639 / PEP 735 (`[dependency-groups]`) 标准，
默认目标运行时升级至 Python 3.14，并将全部运行与开发依赖升级到最新安全版本（包含 `soupsieve` 4.1.3，
修复 CVE-2026-126190~126193；以及 `openai` 3.60.0、`pycryptodome` 4.6.0、`onnxruntime` 1.32.0、
`numpy` 2.5.5、`opencv-python[-headless]` 5.1.0.95、`multidict` 7.2.1、`certifi` 2026.11.20、`isort` 9.0.2 等）。

已有安装先更新仓库文件: Windows 下重新运行 `启动.bat` 会自动同步依赖,
Linux/macOS 下执行对应的 `scripts/setup-*.sh`（若此前使用的是 Python 3.11，需加 `--force` 重建环境）。
日常启动检查是离线版本校验, 不会查询最新漏洞数据库; CI 会对锁文件中的全部平台及开发依赖执行 `pip-audit`,
并检查 `pyproject.toml`、`poetry.lock` 与导出的 `requirements.txt` 一致。
审计无告警表示当次数据库未报告已知漏洞, 不代表不存在未知漏洞。
