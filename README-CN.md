# BlackEngine-AudioInput

[English](README.md) | 简体中文

BlackEngine 可选音频输入扩展，独立版本管理，MIT 开源。
**当前只有初始文档，不含已发布的源码、麦克风采集提供者或生产 API。**

首个计划阶段是纯 Wang 合成 PCM16 小端 48 kHz 单声道采集控制器：
精确 MediaDevices 会话/设备代次验证、单调时间戳和序列、预分配环形缓冲区、
整块溢出计数，以及独立的 Capture/Monitor/Send 路径。监听和发送默认关闭，
授权开启不回放旧数据。不隐式访问设备或发送音频。

真实系统权限、设备枚举及 WASAPI/Core Audio typed native provider 为后续独立阶段，
目标 CWANG=0，不使用旧 raw Ptr 桥接。待 MediaDevices 精确公开依赖及正式 Wang
编译器验证后，完成严格合成测试；当前不发布版本标签、不宣称真机能力。
