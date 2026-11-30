# Sim-BIM Agent

Sim-BIM Agent 是一款面向建筑性能研究的建模与审阅工具。建筑师和研究人员可以利用已有的平面图、立面图或带纹理的三维网格，建立包含楼层、房间、墙体和门窗的轻量化建筑模型，在浏览器中检查空间关系，并核对建模依据。

[演示视频](https://htmlpreview.github.io/?https://github.com/CRIBE-Lab/Sim-BIM-Agent/blob/gh-pages/index.html) · [下载 Windows 桌面版](https://github.com/CRIBE-Lab/Sim-BIM-Agent/releases/latest)

![利园六期模型中选中的外窗，以及对应的构件属性](https://raw.githubusercontent.com/CRIBE-Lab/Sim-BIM-Agent/gh-pages/media/workbench-model.jpg)

## 模型审阅

**从整栋建筑查看单个构件。** 楼层分解与剖切视图便于查看建筑内部。点选一扇外窗，可以看到它所在的楼层、所属房间、对应墙面和窗面面积。

**识别需要复核的部分。** 以上图选中的外窗为例，原始资料可以辨认出深色玻璃，玻璃厚度则标为推定值。置信度视图还可按空间几何的证据等级着色，帮助审阅者定位需要补充资料的部位。

## 修订与共享

审阅时可以直接选中构件，用自然语言描述改动，例如「将这扇窗的窗台抬高 0.20 米，保持窗顶高度」。工作台为修订结果保留独立版本，便于回看原方案。模型可导出为单个 HTML 文件，协作者无需安装工作台即可离线查看。

## 开始使用

下载并解压 Windows 桌面版。安装 [uv](https://docs.astral.sh/uv/getting-started/installation/) 后，在程序目录的 PowerShell 中运行以下命令，再双击 `Start.cmd` 打开工作台。

```powershell
uv python install 3.12
.\setup.ps1
```

使用自己的建筑资料时，需安装 [DeepSeek Harness 桌面版](https://www.deepseek.com/zh/download/)，并在工作台连接模型服务。选择项目文件夹，添加 PNG 图纸或 GLB 网格，即可开始建模。任务资料会发送到所选模型服务。

<details>
<summary>运行离线示例</summary>

无需模型账号即可生成内置的两房间示例。请指定一个新的输出目录。

```powershell
.\Start.cmd demo --output "$env:USERPROFILE\Sim-BIM-Data\demo-001"
```

</details>

[第三方许可](scripts/tool_scripts/vendor/README.md)
