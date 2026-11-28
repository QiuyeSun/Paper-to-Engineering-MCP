# Paper-to-Engineering MCP

Run power-flow experiments from an MCP client on your own machine. The server can find a published method, check whether its assumptions fit a target network, run an available implementation, and verify the resulting network equations. It includes the IES134 electricity, gas, heating and cooling test system.

**[Download the installable bundle](https://github.com/QiuyeSun/Paper-to-Engineering-MCP/releases/latest/download/ai4r-mcp.zip)** · [Release notes](https://github.com/QiuyeSun/Paper-to-Engineering-MCP/releases) · [Research project](https://github.com/QiuyeSun/Paper-to-Engineering)

## Install on macOS or Linux

Download `ai4r-mcp.zip` using the link above. The archive contains the Python source, method records, executable cases, data, attribution notices, and a Chinese and English setup guide. From the download directory, using Python 3.11:

```sh
unzip ai4r-mcp.zip
cd ai4r-mcp
python3.11 -m venv .venv
.venv/bin/python -m pip install '.[exec]'
.venv/bin/ai4r-mcp --version
```

In your MCP client, add a **stdio** server. Set the command to the absolute path printed by the following command and leave the arguments empty.

```sh
echo "$PWD/.venv/bin/ai4r-mcp"
```

## Try the IES134 base case

Ask the client to call `run_ies134_powerflow` with `{"condition":"base"}`. In the tested v0.3.0 bundle, the base case converges, passes the independent equation checks and returns a minimum voltage of approximately **0.975748 p.u. at N129**. The local server can run this example without a model API key.

To explore a paper implementation, call `list_method_packages` and choose an entry. The v0.3.0 bundle exposes 12 tools and contains 241 method records, three executable paper-method packages and nine class baselines. The bundled README documents the inputs, units and verification status for each tool.

## 中文使用说明

点击上方下载链接获取完整安装包。按安装步骤配置本机 MCP 客户端后，可先让它“计算 IES134 的基准工况，报告最低电压的节点、标幺值和独立核验结果”。若要运行论文方法，先列出可执行方法包，再选择适用工况。详细客户端配置、数据出处与引用方式见压缩包内的 README 和 NOTICE。

Platform code is distributed under Apache-2.0. The bundle’s LICENSE and NOTICE identify the terms and attribution for the included datasets, standard cases and components.
