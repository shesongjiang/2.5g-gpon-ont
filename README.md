# 【2.5G 光猫】GPON(XPON ONT)

> **立创开源平台项目地址(含完整 EDA 工程、附件资料):**
> <https://oshwhub.com/ssj1322320585/25g-light-cat>

2.5G 光猫(1×2.5GE + 1GE XPON ONT)专为电信运营商 FTTO(办公)、FTTD(桌面)、FTTH(家庭)宽带接入设计。拥有一个 2.5G 网口和一个千兆网口,可突破千兆宽带 1000 兆网速限制。产品外观小巧,散热性、稳定性都很好,直接替代猫棒和光纤收发盒。建议搭配带 2.5G 网口的电脑和路由器使用,才能发挥最大性能。

> 使用前需要确认自家现有光猫类型:支持 XGPON / GPON / EPON,暂不支持 10GEPON。

## 视频链接

- 哔哩哔哩:<https://www.bilibili.com/video/BV1GuCZYNEeN/>
- 抖音:<https://v.douyin.com/iSYJjcBx>

## 亮机与细节图片

![](https://image.lceda.cn/oshwhub/9d13b5f3b48846f09a16f7c0dfcc3ceb.jpg)
![](https://image.lceda.cn/oshwhub/3a9c302c3b124cc68e9ecd62046a169a.png)
![](https://image.lceda.cn/oshwhub/debfc7cc5fd848f49eadda8860372559.jpg)
![](https://image.lceda.cn/oshwhub/08f5ff2f9c5e4efb8c9a9d3c0bdd969d.jpg)
![](https://image.lceda.cn/oshwhub/9f3bb575804f4d528c9fb5f4464acf6b.jpg)
![](https://image.lceda.cn/oshwhub/c9385865e6ff430dbbc53ae9327353d8.png)

## 项目参数

### 硬件参数

- 电源:DC 12V, 0.5A,外部 AC-DC 电源适配器
- 接口:1×2.5GbE + 1×GE
- 指示灯:POWER, PON, LOS, WAN, LAN1, LAN2

### PON 接口

- 1 个 XPON 端口(EPON PX20+ & GPON Class B+)
- SC 单模,SC/UPC 连接器
- TX 光功率:0~+4dBm;RX 灵敏度:-27dBm
- 过载光功率:-3dBm(EPON)或 -8dBm(GPON)
- 传输距离:20KM;波长:TX1310nm / RX1490nm

### LAN 接口

- 2.5G 网口:链接速率 2.5Gbps
- 1G 网口:链接速率 1Gbps

## 软件功能

- **XPON 模式**:双模,自动接入 EPON/GPON OLT
- **上行模式**:桥接和路由模式
- **异常保护**:检测流氓 ONU,硬件断电告警
- **防火墙**:DDoS,基于 ACL/MAC/URL 的过滤
- **基本功能**:MPCP 发现和注册;Mac/LOID/Mac+LOID 认证;三网合一;DBA 带宽;自动检测、自动配置和自动固件升级;SN/Psw/LOID/LOID+Psw 认证
- **告警功能**:断电告警、端口循环检测、网络连接丢失告警
- **LAN 功能**:端口速率限制、环路检测、流量控制、风暴控制
- **VLAN 功能**:标签模式、透明模式、中继模式(≤8 VLANs)、1:1 转换模式(≤8 VLANs)、自动检测 VLAN
- **组播功能**:IGMPv1/v2/Snooping,最大组播 VLAN 数 8,最大组播分组数 64
- **QoS 功能**:4 个队列,支持 SP 和 WRR、802.1P
- **L3 功能**:IPv4、DHCP/PPPoE/静态 IP、静态路由、NAT
- **管理功能**:CTC OAM 2.0/2.1、ITU-T G.984.x OMCI、TR069/WEB/TELNET/CLI

## 原理图解析(硬件说明)

使用方案:

- CPU:RTL9601D
- 2.5G PHY:RTL8221B
- BOB:GN25L95
- BOSA:GPON
- 存储:SPI NOR Flash

![](https://image.lceda.cn/oshwhub/97ccc0c5d18f4f978315a4e387185492.png)

### 电源树

输入 12V,由两路 DC-DC 输出 3.3V 和 0.9V;CPU 内部 DC-DC 和 LDO 分别输出 1.05V、1.8V。

- CPU 3.3V 由 RT7294CGJ6F 提供
- CPU 1.05V / 1.8V 由 CPU 内部 DC-DC 和 LDO 提供
- 2.5G PHY 0.9V 由 RT7294CGJ6F 提供

![](https://image.lceda.cn/oshwhub/e3e28b77a2674e4daa5b8393e620bc4a.png)

### DC 输入电路

两种输入方式:TYPE-C 输入(PD 诱骗芯片输出 12V)或 DC 头输入 12V 适配器(PD 诱骗芯片已 NC;9V 输入也可以,但需调整 VREF 电阻,见 ONU 掉电检测电路)。

![](https://image.lceda.cn/oshwhub/3f641962f8c746ada85f8fc94d21d130.png)
![](https://image.lceda.cn/oshwhub/2426b6d6af7f46d4ab3c1172f06e20bb.png)

### DC-DC 电路

- RT7294CGJ6F 将 12V 降压至 0.95V 给 2.5G PHY(FB 0.6V:0.6×(1+34/58)=0.95V)
- RT7294CGJ6F 将 12V 降压至 3.3V 给 RTL9601D(0.6×(1+100/22.1)=3.32V)

![](https://image.lceda.cn/oshwhub/49017cf0086d41a2be70302bc8cff822.png)
![](https://image.lceda.cn/oshwhub/c16d6f3252fe468c9757925a7e7244d5.png)

### RTL9601D 主控与配置

最小系统:连接好内部 DC-DC 和 LDO 输出,外置 48M 晶振,每个电源输入引脚都需要放置电容。硬件配置字需配置 3 个电阻:

1. Flash 型号:Nor Flash 选 0,NAND Flash 选 1
2. 内部 DC 输出:使用选 1,不使用选 0
3. SPI 地址位:选择浮空

![](https://image.lceda.cn/oshwhub/64641a33fbb04cb9b96df86bf150e050.png)
![](https://image.lceda.cn/oshwhub/1a23da1139cc4e5a9846f70646f389ca.png)

### ONU 掉电检测 / 复位 / 串口 / 指示灯 / Flash

- 掉电检测:电阻分压将 12V 分压至 1.5V(R2/(R1+R2)×Uin=Uout)
- 复位:常用按键拉低复位电路
- 串口:RX/TX 接 1K 电阻上拉
- 指示灯:电源、PON_LINK、1G 网口链接、LOS、2.5G 网口链接
- Flash:普通 SOP8 Nor Flash,WP 接上拉

![](https://image.lceda.cn/oshwhub/a65b4ce8b8c54d4da34279e1eebfb87e.png)
![](https://image.lceda.cn/oshwhub/72d98a2795a841ac9d28a2a43ed99bcd.png)
![](https://image.lceda.cn/oshwhub/f1c761d0852447a3b2373f7b994cbb67.png)
![](https://image.lceda.cn/oshwhub/976d4e739d9b41e6a8072b705883218a.png)
![](https://image.lceda.cn/oshwhub/863414e7ac3b463eb701fba5faeb85ec.png)

### BOB 电路

GN25L95 是低成本组合式突发模式激光器驱动器和限幅放大器,专为 GPON ONU 应用设计,具有自动消光比控制功能。BOSA 器件参数:2.5G SC/UPC TX1310nm RX1490nm(可直接搜索 GPON BOSA)。

参考资料:

- GPON 眼图介绍:<http://www.ictest8.com/a/Principle/2023/08/XGPON.html>
- BOSA 器件介绍:<https://blog.csdn.net/m0_46139529/article/details/119216690>

![](https://image.lceda.cn/oshwhub/c71c995b16974b279a6158110dad523b.png)

### 网口电路

使用分离式变压器方案,成本较低。分离式变压器介绍:<https://blog.csdn.net/weixin_44568912/article/details/133758881>

![](https://image.lceda.cn/oshwhub/52a4d5d372884906a96763555e1fa0d8.png)

### 2.5G PHY 电路

Realtek RTL8221B(I)-VM-CG:高度集成的以太网 PHY 收发器,兼容 10BASE-Te / 100BASE-TX / 1000BASE-T / 2.5GBASE-T,与 IEEE 802.3 标准和 NBASE-T Alliance PHY 完全兼容;MAC 与 PHY 之间通过 SERDES 接口(SGMII / HiSGMII / 2500Base-X)传输。

![](https://image.lceda.cn/oshwhub/a25a2679e58242bfb8d648a976e75078.png)
![](https://image.lceda.cn/oshwhub/4fac7eb7d1c242d696930c9463e70291.png)

## PCB 设计

4 层板设计(顶层、GND 层、电源层、底层),体积更小。做了阻抗设计,使用立创阻抗计算机计算,叠层使用 JLC04161H-3313 阻抗,网口和 HSGMII 使用 100Ω 阻抗(不做阻抗也可以用)。

![](https://image.lceda.cn/oshwhub/88402631475244f1b808899fae43ad1e.png)
![](https://image.lceda.cn/oshwhub/8202b12ec7694c06b878f8e008fba907.png)
![](https://image.lceda.cn/oshwhub/068d3af13e62439c946541bf875d67bc.png)
![](https://image.lceda.cn/oshwhub/4e0a6373563e41d28c169d11f35b8cd8.png)
![](https://image.lceda.cn/oshwhub/ae50bbd9e8b243ee95009848f9242180.png)

## 外壳部分

![](https://image.lceda.cn/oshwhub/522df04020914533b648a4b1af2c6e28.png)
![](https://image.lceda.cn/oshwhub/aa7f474aad774de08db603b575b0b48f.png)

## 固件地址

<https://github.com/Anime4000/RTL960x/discussions/179>

使用 VSOL_V2802RH 的固件,也可以使用 RTL9601D 其他板子的固件,通刷。

## 固件烧录

使用 CH341 编程器直接烧录:选择固件 → 选择芯片型号(此处使用 PY25Q32H,可用其他厂家 25Q32 系列)→ 点击编程等待完成。

![](https://image.lceda.cn/oshwhub/739fce3fcfd04cda9308de5cedc80792.png)
![](https://image.lceda.cn/oshwhub/7ef45fcfce33410792e376e703bafdd2.png)
![](https://image.lceda.cn/oshwhub/03c288fb670e42ceac6a071902956dd6.png)
![](https://image.lceda.cn/oshwhub/349d257dab724a489339880607f4e807.png)

## 软件使用介绍

1. 烧录后串口查看 log(波特率 115200),重点关注两条:
   - 找到激光驱动器 IC:GN25L95;固件已集成 A2 表,EEPROM 不需要,找不到 EEPROM 属正常
   - 能读到 2.5G PHY RTL8221B 的 ID(读不到请检查焊接)
   - 完整正常 log 见立创项目附件
2. 检查 BOSA 是否正常发光:telnet 连接光猫(默认网关 192.168.100.1,默认账户 admin / Ssj123456),输入长发光命令:

```
diag
debug gpio set pin 14 databit 0
debug gpio set pin 14 state enable
debug gpio set pin 14 mode output
debug gpio set pin 13 databit 0
gpon set force prbs23
```

   使用光功率计测量,正常应有 +4dBm 光功率。
3. 配置教程:
   - 桥接模式:最后一步绑定网口选择 LAN1,**千万不要两个网口同时绑定**,会导致后台无法进入
   - 拨号模式:最后一步绑定网口选择 LAN1
   - 参考:<http://www.360doc.com/content/24/0201/09/21435004_1112867640.shtml> 、<https://adym.cc/geleijc/1147.html>

测试链路(桥接模式):

```
外网交换机 --> 魔改中兴 OLT --> DIY 2.5G 光猫 --> DIY 2.5G USB 网卡 --> PC 电脑
```

其中 DIY 2.5G USB 网卡为作者另一个开源项目:<https://oshwhub.com/ssj1322320585/rtl8156b>

实测外网速度(使用千兆交换机,只能跑到千兆上限):

![](https://image.lceda.cn/oshwhub/3a9c302c3b124cc68e9ecd62046a169a.png)

## 工程文件

完整的嘉立创 EDA 工程(SCH/PCB/BOM、固件附件等)请在立创开源平台项目页登录后查看并下载:

<https://oshwhub.com/ssj1322320585/25g-light-cat>
