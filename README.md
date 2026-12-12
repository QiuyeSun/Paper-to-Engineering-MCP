# Paper-to-Engineering MCP

Run power-flow experiments from an MCP client on your own machine. The server can find a published method, check whether its assumptions fit a target network, run an available implementation, and verify the resulting network equations. It includes the IES134 electricity, gas, heating and cooling test system.

**[Download the installable bundle (v0.4.2, p2e-mcp.zip)](https://github.com/QiuyeSun/Paper-to-Engineering-MCP/releases/latest/download/p2e-mcp.zip)** · [Release notes](https://github.com/QiuyeSun/Paper-to-Engineering-MCP/releases) · [Research project](https://github.com/QiuyeSun/Paper-to-Engineering)

## Install on macOS or Linux

Download `p2e-mcp.zip` using the link above. The archive contains the Python source, method records, executable cases, data, attribution notices, and a Chinese and English setup guide. From the download directory, using Python 3.11:

```sh
unzip p2e-mcp.zip
cd p2e-mcp
python3.11 -m venv .venv
.venv/bin/python -m pip install '.[exec]'
.venv/bin/p2e-mcp --version
```

In your MCP client, add a **stdio** server. Set the command to the absolute path printed by the following command and leave the arguments empty.

```sh
echo "$PWD/.venv/bin/p2e-mcp"
```

## Install on Windows 11

In PowerShell, from the download directory, using Python 3.11 (`winget install Python.Python.3.11`):

```powershell
Set-ExecutionPolicy -Scope Process RemoteSigned -Force
$env:PYTHONUTF8 = "1"
Expand-Archive p2e-mcp.zip -DestinationPath .
cd p2e-mcp
py -3.11 -m venv .venv
.venv\Scripts\python -m pip install ".[exec]"
.venv\Scripts\p2e-mcp.exe --version
```

Use the absolute path of `.venv\Scripts\p2e-mcp.exe` as the stdio command. In JSON configuration files, write each backslash as `\\`.

## Client setup

The bundled README gives ready-to-paste configuration for WorkBuddy, CodeBuddy, TRAE, 通义灵码 (Lingma), Qwen Code, Kimi Code, Cherry Studio (with DeepSeek or GLM models), Claude Code, Cursor and Codex.

## Try the IES134 base case

Ask the client to call `run_ies134_powerflow` with `{"condition":"base"}`. In the v0.4.2 bundle (tested on macOS; the server code is unchanged from v0.4.1, which was also tested on Windows 11), the base case converges, passes the independent equation checks and returns a minimum voltage of approximately **0.975748 p.u. at N129**. The local server can run this example without a model API key.

To explore a paper implementation, call `list_method_packages` and choose an entry. The v0.4.2 bundle exposes 12 tools and contains 240 method records, three executable paper-method packages and nine class baselines. The bundled README documents the inputs, units and verification status for each tool.

## 中文使用说明

点击上方下载链接获取完整安装包。按安装步骤（macOS/Linux 或 Windows 11）安装后，在本机 MCP 客户端中添加该服务（WorkBuddy、CodeBuddy、TRAE、通义灵码、Qwen Code、Kimi Code、Cherry Studio 等国产智能体的写法见压缩包内 README），即可先让它“计算 IES134 的基准工况，报告最低电压的节点、标幺值和独立核验结果”。若要运行论文方法，先列出可执行方法包，再选择适用工况。详细客户端配置、数据出处与引用方式见压缩包内的 README 和 NOTICE。

Platform code is distributed under Apache-2.0. The bundle’s LICENSE and NOTICE identify the terms and attribution for the included datasets, standard cases and components.
