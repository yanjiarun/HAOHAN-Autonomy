# HAOHAN Autonomy

浩瀚自主飞行平台的硬件配置、结构设计与软件部署资料。

## 硬件总览

![硬件组成与连接](assets/hardware-overview.png)

## 硬件清单

按单架无人机及一套地面设备统计，分为设备（A）、线材（B）、结构件（C）和紧固件与辅材（D）四类。

| 编号 | 名称 | 图片 | 数量 | 备注 |
| :---: | --- | :---: | :---: | --- |
| <span class="group-start">A01</span> | 浩瀚垂起 Y3 倾转固定翼无人机 FireFly Vtol | <img src="assets/浩瀚垂起Y3.png" alt="浩瀚垂起 Y3" width="120"> | 1 | SEMI 半套机（含空速计） |
| A02 | NVIDIA Jetson Orin NX | <img src="assets/Orin NX.jpeg" alt="Orin NX" width="110"> | 1 | Super 16GB<br> HZHY-AI319UAV 载板 |
| A03 | USB 3.0 工业相机 | <img src="assets/USB工业相机.png" alt="USB工业相机" width="80"> | 1 | 2.8mm 115° (无畸变) |
| A04 | 雷迅 P8 数传 | <img src="assets/P8数传.jpg.avif" alt="P8数传" width="80"> | 1 套 | 含天空端与地面端 |
| A05 | 乐迪 R12DSE 迷你接收机 | <img src="assets/R12DSE.jpg.avif" alt="12DSE迷你接收机" width="80"> | 1 | 支持SBUS信号 |
| A06 | 乐迪 AT9S PRO 遥控器 | <img src="assets/AT9SPRO.png" alt="AT9SPRO" width="90"> | 1 | — |
| A07 | Type-C 转 USB 3.x Hub | <img src="assets/绿联TypeC扩展坞.png" alt="Type-C转USB3.xHub" width="80"> | 1 | Type-C 转 USB 3.0\*4|
| A08 | 动力电池 | <img src="assets/动力电池4S2P.png" alt="动力电池" width="80"> | 1 | 全极耳 21700, 4S2P, 9Ah |
| A09 | 12V BEC模块 | <img src="assets/BEC模块.jpeg" alt="BEC模块" width="80"> | 1 | ezuav高压版<br> 输入 4-18S, 输出 12V/10A<br> 带消火花电路 |
| <span class="group-start">B01</span> | Orin – 飞控 Type-C 数据线 | <img src="assets/立弯款TypeC数据线.png" alt="Orin飞控数据线" width="80"> | 1 | Type-C, 立弯款, 0.15m |
| B02 | Type-C 转接头 | <img src="assets/L型侧弯TypeC转接头.png" alt="Type-C转接头" width="80"> | 1 | L 型侧弯 |
| B03 | 接收机 – 飞控 SBUS 线 | <img src="assets/JR公对公杜邦线.png" alt="JR公对公杜邦线" width="80"> | 1 | JR 公对公扭线, 150mm |
| B04 | P8 机载端 – USB Hub数据线 | <img src="assets/USB转TypeC数据线.png" alt="USB转Hub数据线" width="80"> | 1 | USB-A 转 Type-C, 0.25m |
| B05 | P8 机载端 – 飞控串口线 | — | 1 | 定制 GP1.25 6P 转 4P 串口线<br> 仅未搭载 Orin 时使用 |
| B06 | P8 地面端 – 笔记本数据线 | — | 1 | Type-C, P8 套装原配 |
| B07 | P8 地面端电源与供电线 | — | 1 套 | XT60 转 XT30<br> 独立电池供电（12～60 V, >2.5 A ） |
| <span class="group-start">C01</span> | Orin 外壳 V4 | <img src="assets/orin-case.png" alt="Orin 外壳 V4" width="110"> | 1 | [SolidWorks](hardware/ORIN外壳.SLDPRT) · [3MF](hardware/ORIN外壳.3mf)<br> ASA 打印 |
| C02 | Orin 底座固定件 | <img src="assets/orin-mount.png" alt="Orin 底座固定件" width="110"> | 1 | [3MF](hardware/ORIN固定件.3mf) · [装配参考](hardware/固定件装配体.SLDASM)<br> ASA 打印 |
| C03 | 碳纤维安装板 | <img src="assets/mounting-plate.png" alt="碳纤维安装板" width="110"> | 2 | [DWG](hardware/固定件.DWG) · [SolidWorks](hardware/固定件.SLDPRT)<br> 160\*60\*3 mm <br> 定制碳纤维板切割 |
| C04 | P8 数传外壳 | <img src="assets/p8-case.png" alt="P8 数传外壳" width="110"> | 1 套 | [顶部](hardware/P9外壳-顶部.3mf) · [底部](hardware/P9外壳-底部.3mf)<br> ASA 打印 |
| C05 | P8 外壳卡扣 | — | 1 | [SolidWorks](hardware/卡扣.SLDPRT) · [3MF](hardware/卡扣.3mf)<br> ASA 打印 |
| <span class="group-start">D01</span> | 碳纤维安装板紧固件 | — | 1 套 | 圆头内六角螺钉 M3\*10 (4颗)<br> 圆头内六角螺钉 M3\*12 (4颗)<br> 螺柱 M3\*D5\*35mm (4根) |
| D02 | 碳纤维安装板缓冲垫 | — | 1 | 白色耐高温硅胶发泡板<br> 厚 1mm, 裁剪尺寸 62\*400mm |
| D03 | Orin 底座与安装板紧固件 | — | 1 套 | 沉头内六角螺钉 M3\*8 (4颗)<br> 尼龙锁紧螺母 M3 (4颗) |
| D04 | Orin 与外壳固定螺钉 | — | 4 | 圆柱头内六角螺钉 M3\*10 |
| D05 | P8 外壳与安装板紧固件 | — | 1 套 | 圆头内六角螺钉 M3\*25 (4颗)<br> 螺柱 M3\*D5\*12mm (4根) |
| D06 | 扎带 | — | 按需 | 长 150mm, 宽 2.5mm<br> 长 300mm, 宽 3.6mm |

结构设计与加工文件见 [hardware/](hardware/)。

## 软件

基于 ROS 2 实现飞控通信、指令分发、插件化控制、视觉导航与数据采集，支持在 Orin NX 上通过 Docker 部署。源码及使用说明见 [swarm2](https://github.com/yanjiarun/swarm2)（私有仓库）。