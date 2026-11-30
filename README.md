# Sim-BIM Agent

Sim-BIM Agent 面向建筑性能仿真，从建筑图纸、带纹理的三维网格和文字说明中提取建筑信息，生成轻量化建筑模型。模型描述楼层、空间、边界面、开口及其连接关系，并保留构件属性的判定依据，供复核与修订。

[演示视频](https://htmlpreview.github.io/?https://github.com/CRIBE-Lab/Sim-BIM-Agent/blob/gh-pages/index.html)

## 安装

在 Windows 上下载并解压[桌面发行包](https://github.com/CRIBE-Lab/Sim-BIM-Agent/releases/latest)。安装 [uv](https://docs.astral.sh/uv/getting-started/installation/) 后，在程序目录打开 PowerShell，执行以下命令。

```powershell
uv python install 3.12
.\setup.ps1
```

## 运行

双击 `Start.cmd` 打开工作台。使用项目资料建模时，需安装 [DeepSeek Harness 桌面版](https://www.deepseek.com/zh/download/)，并在工作台中连接模型服务。

选择工作区，添加 PNG 图纸或 GLB 网格，点击「运行」。输入资料将发送至所选模型服务。建模完成后，可在工作台中复核、修订模型，并导出可离线查看的 HTML 文件。

内置示例可在本地运行，输出目录须为新目录。

```powershell
.\Start.cmd demo --output "$env:USERPROFILE\Sim-BIM-Data\demo-001"
```

[第三方许可](scripts/tool_scripts/vendor/README.md)
