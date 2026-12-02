# Image-generation prompt — NOMAD iPhone 16

## Master prompt (Chinese)

请以提供的 NOMAD 三屏截图作为风格基准，制作一张高保真、精致的 Apple iPhone 16 **标准版** UI 产品预览图。画面为三台大小一致、正面直视、边缘对齐的 iPhone 16 设备，从左到右展示【登录】【定位】【重量】。每块屏幕严格以 **393 × 852 pt** 的界面比例设计（@3×：1179 × 2556 px），设备具有符合 iPhone 16 标准版的灵动岛、状态栏、屏幕圆角和 Home Indicator。不要使用 Pro / Plus / Max 外观比例。

整体视觉采用 **NOMAD Airy Precision** 设计语言：大量纯白留白、高端智能旅行硬件质感、深海军蓝标题、品牌蓝到青色的克制渐变、浅冰蓝色轻柔曲线、圆润精确的卡片、细腻描边和轻阴影。全部中文字体统一使用 **PingFang SC 苹方**，文字清楚且符合 Apple iOS 原生导航与交互风格，图标使用 SF Symbols 风格。

左侧【登录】：上半部居中大号蓝青渐变 NOMAD 品牌字样，下方一个真实写实、灰黑色编织/皮革材质、金属包边和少量金色硬件细节的智能行李袋，背景以淡蓝曲线轻轻衬托；底部为电子邮件、密码圆角描边输入框、忘记密码链接、一个蓝色主按钮“登录”和注册链接。此屏不设底部 Tab Bar。

中间【定位】：顶部白底导航栏含通知、居中 NOMAD 字样、个人资料图标；主体为清浅低饱和街道地图，上有蓝色定位点、柔和同心圆范围光晕和同款行李袋定位徽标；地图右侧两个圆形控制按钮；接近底部有白色悬浮信息卡，显示小型行李产品缩略图、模拟地址、距离与“在线”状态；底部四栏原生 Tab Bar，“定位”高亮。

右侧【重量】：共享顶部导航栏，主体为大号深蓝数字“17.5 kg / 23 kg”，下方蓝青渐变胶囊进度条，辅助说明“已用 76%”与“剩余 5.5 kg”；中央出现与前两屏 **完全一致** 的智能行李袋写实产品图；设备名称“Cassie 的 NOMAD-MOD2”；底部浅蓝色行程信息卡显示 PVG → LAX 以及“经济舱”；底部四栏 Tab Bar，“重量”高亮。

渲染为精致、亮调、均匀的产品展示摄影构图：白色或很浅的冷白灰背景、三台设备等距排列、金属细边框、柔和真实落影、无斜视透视、无多余装饰。文本需尽量清晰、对齐准确、信息正确。对任何生成的图像，必须在后续实际 UI 实现中人工校对文本和安全区域。

## Negative constraints

- No Android / Material Design
- No iPhone Pro, Plus or Max proportions
- No heavy glassmorphism / neon glow / dark mode
- No colorful saturated base map
- No unrelated luggage product between screens
- No crowded cards or oversized nav icons
- No English and Chinese fonts mixed arbitrarily
- No incorrect math in the weight summary
- No content beneath Dynamic Island or home indicator

## When implementation is the actual goal

Image generation only produces a **visual preview**. To build editable Figma frames or application source, use real layout components, native safe-area constraints, actual typography, valid icons and reusable semantic tokens. Do not treat AI-rendered text or coordinates as a technical specification.
