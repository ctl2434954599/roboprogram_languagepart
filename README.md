# roboprogram_languagepart
这是本人大一上学期12.12日参加深度机智黑客松比赛负责的part，本人负责将用户的语音收集，转化为文字，再通过llm变为physbrain模型可理解的prompt。

完整开发历史、失败修复与测试批次见 [开发日志](开发日志.md)。

## 已完成：声音采集、中文 ASR 与理解 Agent

采用 [FunASR 官方 ONNX Runtime](https://github.com/modelscope/FunASR/tree/main/runtime/python/onnxruntime) 的中文 Paraformer INT8 和 WebRTC VAD。支持电脑麦克风采集、自动分段、WAV保存/回放、本地中文转写、逐段记录与耗时显示。

已接通采音、ASR 与确定性理解 Agent，支持同一窗口查看原话、物品、数量和视觉条件。PhysBrain 网络调用及机器人运动尚未验收。

## Windows 使用

1. 安装 Python 3.12 和 Git，克隆本仓库。
2. 首次使用双击根目录 `安装ASR并准备模型.cmd`，联网安装依赖并下载官方模型。
3. 以后双击根目录 `启动语音理解Demo.cmd`；只检查 ASR 时也可使用 `启动语音转文字Demo.cmd`。
4. 等待“模型已就绪”，选择麦克风并开始监听。
5. 说一句中文，连续超过2秒无人声后自动保存和识别。识别结果显示在窗口和终端；停止监听后可回放。

模型、个人录音、转写及运行数据保存在本机runtime目录，不上传GitHub。安装入口按脚本定位根目录，不依赖终端当前路径。

## 已有验证

- 截至2026-12-11口语修复版本：94项语言测试＋80项Agent测试，共174项通过，依赖检查通过。
- 本机4.82秒真实录音连续识别三次，组件耗时0.172/0.109/0.141秒；首次加载与预热约7.58秒。
- 2秒静音等待另计。数字是该电脑、该录音的测量，不是其他硬件或输入的保证，也不是准确率结论。
- 模型预加载、就绪显示、关闭释放和CMD跨目录启动已检查；现场新语句、噪声和连续多轮效果需人工验收。

在仓库根目录执行测试：

```powershell
.\.venv-language\Scripts\python.exe -m unittest discover -s tests/language
```

## 文件

- `zhike/language/`：语言模块、ASR、录音Demo及说明。
- `tests/language/`：回归和边界测试。
- [录音说明](zhike/language/STEP_01_RECORDING.md)
- [ASR与验收说明](zhike/language/STEP_02_ASR.md)
- [后续自动上传约定](AGENTS.md)
- [理解Agent与语音验收](visual_language_agent/ASR_AGENT_DEMO.md)
- [开发日志与测试台账](开发日志.md)

每完成一个part并通过对应检查后，按用户授权更新开发日志、提交并同步推送本个人仓库main与团队ctl_language；团队主分支合并仍走PR。

最新改进：2秒静音分段、界面事件合并、历史上限与模型空闲释放。详见 [稳定性记录](zhike/language/STABILITY_UPDATE.md)。

轻量噪声过滤已接入：连续人声证据、自适应背景门控、实际播放隔离接口与Demo测试入口；[验收说明](zhike/language/NOISE_FILTER.md)。不增加模型依赖，不包含声纹识别。
