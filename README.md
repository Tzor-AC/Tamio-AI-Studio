# Tamio AI Studio 3.4.0

Windows x64 本地音频工作台，提供文字朗读、音色训练、人声与伴奏分离、AI 翻唱和音频导出。

## 运行

解压到可写目录，保留 Studio 子目录，启动 Tamio AI Studio 3.4.exe。界面使用 .NET Framework 4.8 和 WPF。

此包包含应用及源码，需要另行配置本地推理环境。当前版本使用固定路径。

- D:\AI\RVC 需要兼容的 RVC 工具、runtime\Scripts\python.exe、FFmpeg、FFprobe、tools\pymss_webui.py 和依赖。
- assets\weights、assets\indices 和 assets\pymss_weights 分别放置音色、索引及分离模型。
- GPT-SoVITS 朗读需要 D:\AI\GPT-SoVITS-v5 及匹配的模型和参考音频。部分预设引用开发机上的音色名称，需按本机环境替换。
- 包内不提供模型、训练素材或推理环境。请仅使用有权处理的音频与音色。

## 翻唱分离

导入整曲后，在 AI 翻唱的「分离」标签调整模型、平滑衔接、双模型比例、人声居中和伴奏回填。已有干声和伴奏时可直接导入两轨。平滑衔接和双模型会增加处理时间。

## 从源码构建

在 Windows PowerShell 中运行 .\src\build.ps1，产物位于 build 目录。Python 工作脚本随构建复制到 Studio 子目录。
