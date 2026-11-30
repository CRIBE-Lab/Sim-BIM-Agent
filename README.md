# Sim-BIM Agent

Sim-BIM Agent 是一款面向建筑仿真的 Windows 建模工具。它可以读取建筑图纸、带贴图的三维网格和文字说明，生成包含楼层、空间、墙面和门窗的轻量模型。你可以在浏览器中检查构件的材料、厚度和判断依据，用自然语言修改模型，最后导出一个可离线打开的 HTML 文件。

<a href="https://htmlpreview.github.io/?https://github.com/CRIBE-Lab/Sim-BIM-Agent/blob/gh-pages/index.html"><img src="https://raw.githubusercontent.com/CRIBE-Lab/Sim-BIM-Agent/gh-pages/media/lee-garden-six.jpg" width="640" alt="播放利园六期建模演示，画面为按楼层展开的建筑模型"></a>

[▶ 观看利园六期（Lee Garden Six）建模演示 · 2 分 27 秒 · 英文旁白与字幕](https://htmlpreview.github.io/?https://github.com/CRIBE-Lab/Sim-BIM-Agent/blob/gh-pages/index.html)

## 在 Windows 上安装

1. 从[最新发行版](https://github.com/CRIBE-Lab/Sim-BIM-Agent/releases/latest)下载 `Sim-BIM-Agent-release-*.zip`，解压到独立文件夹。
2. 安装 uv。如果电脑上还没有 uv，可在 PowerShell 中执行 `winget install --id=astral-sh.uv -e`。[uv 安装说明](https://docs.astral.sh/uv/getting-started/installation/)
3. 在解压后的程序目录重新打开 PowerShell，执行下面两条命令。安装脚本会下载锁定版本的依赖并检查环境。

   ```powershell
   uv python install 3.12
   .\setup.ps1
   ```

4. 双击 `Start.cmd`，在默认浏览器打开本地工作台。要运行自己的建模任务，还需安装 DeepSeek Harness 的 Windows 桌面版，并在工作台连接模型服务。[下载 DeepSeek Harness](https://www.deepseek.com/zh/download/)

## 用自己的建筑资料建模

1. **建立工作区。** 为这栋建筑选择一个独立文件夹。在「模型设置」中登录 ChatGPT、连接 DeepSeek 官方 API，或添加兼容 OpenAI Chat Completions 的服务。选择支持工具调用的主控模型，负责读图的模型还需支持图像输入。
2. **导入资料。** 拖入 PNG 图纸或带贴图的 GLB，填写楼层、朝向或已知尺寸后点击「添加素材组」。每次任务至少需要一张 PNG 或一个 GLB，最多使用一个 GLB。还可以添加建筑说明 JSON，或直接填写「建筑概况」。
3. **生成并复核。** 点击「运行」，在「运行记录」中查看进度。打开结果后，可按楼层核对空间划分、尺寸及门窗位置，点击构件查看判断依据和置信度。
4. **修订与交付。** 在「编辑」中选中构件并描述改动，例如「将这扇窗的窗台抬高 0.20 米，保持窗顶高度」。提交后可在运行记录中查看新旧版本。点击「下载 HTML」可分享模型，也可从工作区取出 `runs/<运行编号>/Sim-BIM.html`。

任务所需资料会发送到你选择的模型服务。模型凭据保存在本机用户目录，素材和历次建模结果保存在工作区。

## 命令行与离线示例

安装后，在程序目录的 PowerShell 运行以下命令，可先检查安装，再用内置的两房间平面生成一个示例模型。这个示例完全在本机运行，无需配置模型账号。输出路径请选择程序目录之外、尚未创建的文件夹。

```powershell
.\Start.cmd doctor
.\Start.cmd demo --output "$env:USERPROFILE\Sim-BIM-Data\demo-001"
```

要重复运行自己的建模任务，复制[综合建模配置模板](config.orchestrator.example.json)，填写输入目录、输出目录、素材路径和模型，再执行以下命令。更多参数见 `.\Start.cmd --help`。

```powershell
.\Start.cmd check .\building-a.json
.\Start.cmd run .\building-a.json --case building-a
```

[查看器第三方许可](scripts/tool_scripts/vendor/README.md)
