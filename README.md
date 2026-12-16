# HAOHAN Autonomy

浩瀚自主飞行平台的软硬件复现资料，涵盖硬件配置、系统连接、结构装配与软件部署。

## 硬件总览

![硬件组成与连接](assets/hardware-overview-pure.png)

## 硬件清单

清单按单架无人机及一套地面设备统计，分为设备（A）、线材（B）、结构件（C）和紧固件与辅材（D）四类。组合件按套统计，套装内含配件无需重复采购。

| 编号 | 名称 | 图片 | 数量 | 来源与说明 |
| :---: | --- | :---: | :---: | --- |
| <span class="group-start">A01</span> | 浩瀚垂起 Y3 倾转固定翼无人机 FireFly Vtol | <img src="assets/浩瀚垂起Y3.png" alt="浩瀚垂起 Y3" width="120"> | 1 | [https://www.haohaninnovation.com](https://www.haohaninnovation.com)<br> 淘宝HAOHAN浩瀚创新企业店 半套机 SEMI 含空速, 3998 元 |
| A02 | NVIDIA Jetson Orin NX | <img src="assets/Orin NX.jpeg" alt="Orin NX" width="110"> | 1 | 淘宝合众恒跃企业店 ORin NX Super 16G套餐, 6998 元 |
| A03 | USB 3.0 工业相机 | <img src="assets/USB工业相机.png" alt="USB工业相机" width="80"> | 1 | 淘宝骆日出品数码旗舰店 2.8mm 115度 (无畸变), 388 元 |
| A04 | 雷迅 P8 数传 | <img src="assets/P8数传.jpg.avif" alt="P8数传" width="80"> | 1套 | 京东CUAV官方旗舰店 P8数传一对套餐, 2599 元 |
| A05 | 乐迪 R12DSE 迷你接收机 | <img src="assets/R12DSE.jpg.avif" alt="12DSE迷你接收机" width="80"> | 1 | 乐迪(RadioLink)京东自营专区, 支持SBUS信号, 100 元 |
| A06 | 乐迪 AT9S 遥控器 | <img src="assets/AT9SPRO.png" alt="AT9SPRO" width="90"> | 1 | 乐迪(RadioLink)京东自营专区, 支持SBUS信号 |
| A07 | 便携显示器 | <img src="assets/便携显示器.jpeg" alt="便携显示器" width="100"> | 1 | 淘宝闪蛇旗舰店 10.5吋/小屏【1280p60Hz】420亮度/100%sRGB VESA孔, 319 元 |
| A08 | Type-C 转 USB 3.x Hub | <img src="assets/绿联Typec扩展坞.png" alt="Type-C转USB3.xHub" width="80"> | 1 | 绿联(UGREEN)京东自营旗舰店, Type-C [基础款] USB 3.0*4, 42.9 元|
| A09 | 动力电池 | <img src="assets/动力电池4S2P.png" alt="动力电池" width="80"> | 1 | 淘宝HAOHAN浩瀚创新企业店 HAOHAN全极耳动力电池4S2P 21700 9Ah穿越机电池, 498 元 |
| A10 | 12V BEC模块 | <img src="assets/BEC模块.jpeg" alt="BEC模块" width="80"> | 1 | 淘宝EzStudio ezuav高压版10A BEC模块 4-18S电池使用(带消火花电路) 12V输出电压, 299 元 |
| <span class="group-start">B01</span> | Orin → 飞控 Type-C 数据线 | <img src="assets/立弯款TypeC数据线.png" alt="Orin飞控数据线" width="80"> | 1 | 海贝思(Hagibis)京东自营旗舰店, 立弯款 0.15米[USB4柔软线]80G+8K, 29.9 元 |
| B02 | Type-C 转接头 | <img src="assets/L型侧弯TypeC转接头.png" alt="Type-C转接头" width="80"> | 1 | 海贝思(Hagibis)京东自营旗舰店, L型侧弯 80G/8K/240W, 23.9 元 |
| B03 | 接收机 → 飞控 SBUS 线 | <img src="assets/JR公对公杜邦线.png" alt="JR公对公杜邦线" width="80"> | 1 | 淘宝航翼电子, 标准型插头-棕红橙-扭线 30芯 150MM(公对公), 0.75 元 |
| B04 | P8 机载端 → USB Hub数据线 | <img src="assets/USB转TypeC数据线.png" alt="USB转Hub数据线" width="80"> | 1 | 海贝思(Hagibis)京东自营旗舰店, USB-A转Type-C数据线 0.25米, 19.9 元 |
| B05 | P8 机载端 → 飞控数据线 | — | 1 | 定制GP1.25 6P转4P 串口线, 仅不带Orin时使用 |
| B06 | P8 地面端 → 笔记本数据线 | — | 1 | 雷迅P8数传套装自带 Type-C 数据线 |
| B07 | Orin → 显示器视频线 | — | 1 | 采购：Orin J17 为 Micro HDMI；另一端按显示器 HDMI 接口选择，仅地面调试使用 |
| B08 | P8 地面端电源与供电线 | — | 1 套 | 雷迅P8数传套装自带 XT60 → XT30 线，接独立电池, 12～60 V 供电能力 >2.5 A，不由电脑 USB 供电 |
| <span class="group-start">C01</span> | Orin 外壳 V4 | <img src="assets/orin-case.png" alt="Orin 外壳 V4" width="110"> | 1 | [SolidWorks](hardware/ORIN外壳.SLDPRT) · [3MF](hardware/ORIN外壳.3mf)<br>现有工程：PLA，层高 0.2 mm，2 层墙，15% 填充 |
| C02 | Orin 底座固定件 | <img src="assets/orin-mount.png" alt="Orin 底座固定件" width="110"> | 1 | [3MF](hardware/ORIN固定件.3mf) · [装配参考](hardware/固定件装配体.SLDASM)<br>使用 2026-11-25 版本；现有工程：PLA，层高 0.2 mm，2 层墙，15% 填充 |
| C03 | 碳纤维安装板 | <img src="assets/mounting-plate.png" alt="碳纤维安装板" width="110"> | 2 | [DWG](hardware/固定件.DWG) · [SolidWorks](hardware/固定件.SLDPRT)<br>模型外廓 160×60 mm 厚 3 mm |
| C04 | P8 数传外壳 | <img src="assets/p8-case.png" alt="P8 数传外壳" width="110"> | 1 套 | 沿用 P9外壳V1；[顶部](hardware/P9外壳-顶部.3mf) · [底部](hardware/P9外壳-底部.3mf)<br>同名 SolidWorks 已附；现有工程：PLA，层高 0.08 mm，2 层墙，15% 填充 |
| C05 | P8 外壳卡扣 | — | 1 | [SolidWorks](hardware/卡扣.SLDPRT) · [3MF](hardware/卡扣.3mf)<br>随 P9外壳V1；数量按外壳装配，打印设置同上 |
| <span class="group-start">D01</span> | 碳纤维安装板固定螺钉螺柱 | — | 1套 | 淘宝金超官方旗舰店, 圆头内六角螺钉 M3\*8 (4颗), 圆头内六角螺钉 M3\*12 (4颗), 螺柱 M3\*D5\*35mm (4根) |
| D02 | 碳纤维安装板固定缓冲 | — | 1 | 淘宝卡思摩五金旗舰店, 白色硅胶发泡板耐高温1毫米厚, 裁剪尺寸 62mm*400mm |
| D03 | Orin 底座与安装板固定螺钉螺母 | — | 1套 | 淘宝金超官方旗舰店, 沉头内六角螺丝 M3\*8 (4颗), 尼龙锁紧螺母 M3 (4颗) |
| D04 | Orin 与外壳固定螺钉 | — | 4 | 淘宝金超官方旗舰店, 圆柱头内六角螺丝 M3\*10 |
| D05 | P8 数传外壳与安装板固定螺钉螺柱 | — | 1套 | 淘宝金超官方旗舰店, 圆头内六角螺钉 M3\*25 (4颗), 螺柱 M3\*D5\*12mm (4根) |
| D06 | 扎带 | — | 按需 | 淘宝CHYJ旗舰店, 国标3\*150宽2.5mm, 国标4\*300宽3.6mm |

加工文件统一保存在 [hardware](hardware/)

## 软件

软件基于 ROS 2，涵盖飞控通信、指令分发、控制插件、视觉导航与数据采集，支持在 Orin NX 上通过 Docker 部署。部署与使用说明见 [swarm2](https://github.com/yanjiarun/swarm2)（私有仓库）。

