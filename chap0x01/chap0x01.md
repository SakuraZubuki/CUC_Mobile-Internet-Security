# 第二章：无线接入网监听
## 实验目的
详细记录实验所使用的无线网卡基本信息
使用asciinema记录一次典型的airodump-ng无线嗅探操作过程（限时一分钟内），在实验报告中附上asciinema播放链接
使用WireShark的 802.11 PSK 解密功能解密分析一个包含「浏览器访问HTTP明文通信网站的完整过程」的抓包结果文件

## 实验内容
### 无线网卡基本信息
![](./img/网卡正面.jpg)
![](./img/网卡反面.jpg)
硬件和软件特性：

无线网卡芯片是 Ralink 802.11n WLAN，
供应商 ID 为 148F，
产品 ID 为 3070，这表明它使用的是 Ralink RT3070 芯片组。
芯片特性：
支持 Wi-Fi 标准：802.11b/g/n
工作频段：2.4GHz
支持监听模式：✅（可以用于无线嗅探）
支持数据包注入：✅（适用于无线安全测试）
驱动支持
：
Linux：rt2800usb（默认驱动）
Windows：需要 Ralink/MediaTek 官方驱动

### 使用 asciinema 记录一次典型的 airodump-ng 无线嗅探操作过程
**安装asciinema**
```bash
sudo apt install asciinema
```
![](./img/安装asciinema.png)
**开始录制**
```bash
asciinema rec my_airodump_session
```
**查看无线网卡并设置监听模式**
```bash
iwconfig
airmon-ng start wlan0
```
![](./img/设置监听模式.png)
**分别进行channel hopping 模式抓包和channel 抓包**
```bash
airodump-ng wlan0mon
airodump-ng -w /home/kali/manbo0 --write-interval 9 wlan0mon
```
![](./img/hoping模式抓包..png)
![](./img/channel模式抓包.png)
完成抓包后通过输入 exit 或按 Ctrl+D 结束录制

**上传本地保存的会话文件**
```bash
asciinema upload my_airodump_session
```
https://asciinema.org/a/3EvInFrtCgnvHo6HMvWQc17Jd
![](./img/获取分享链接.png)

### 使用 Wireshark 的 802.11 PSK 解密功能解密分析一个包含「浏览器访问HTTP 明文通信网站的完整过程」的抓包结果文件；
进入"编辑"--"首选项"--"协议",找到并点击“IEEE 802.11”协议。
编辑“Decryption keys”字段。

**新建 PSK 密钥：**
密钥类型：选择“WPA-PSK/WPA2-PSK”。
密钥值：输入“Induction”。
SSID：输入“Coherer”。
![](./img/设置wpa.png)

**应用解密设置后在上方过滤输入http筛选HTTP 流量**
![](./img/应用解密设置.png)
![](./img/设置http为过滤条件.png)

**任意选择一个http数据包进行分析**
![](./img/分析数据包.png)
从图中可以得出：
```
1069 bytes on wire (8552 bits), 1069 bytes captured (8552 bits): 数据包在介质上的总长度和被捕获的长度，均为 1069 字节。
Header length: 24: Radiotap 头部的长度为 24 字节。
Data Rate: 48.0 Mb/s: 数据传输速率。
Receiver address: Apple_82:36:3a (00:0d:93:82:36:3a): 接收方的 MAC 地址。
Transmitter address: CiscoLinksys_82:b2:55 (00:0c:41:82:b2:55): 发送方的 MAC 地址。
Destination address: Apple_82:36:3a (00:0d:93:82:36:3a): 目的地址。
Source address: CiscoLinksys_82:b2:53 (00:0c:41:82:b2:53): 源地址。
BSS Id: CiscoLinksys_82:b2:55 (00:0c:41:82:b2:55): 基本服务集标识符。
STA address: Apple_82:36:3a (00:0d:93:82:36:3a): 站点地址。
```

## 思考题
### 1.通过分析抓包保存的 pcap 文件：查看统计当前信号覆盖范围内一共有多少独立的SSID？其中是否包括隐藏SSID？
在过滤器输入框中输入 wlan.fc.type_subtype == 0x08，这将筛选出所有 Beacon 帧。
![](./img/查看所有beacon帧.png)
统计 SSID：查看每个 Beacon 帧中的 SSID 信息，统计不同的 SSID 数量。如果某个 Beacon 帧中的 SSID 字段为空（即 SSID: <length: 0>），则表示这是一个隐藏 SSID

### 2.SSID包含在哪些类型的802.11帧？
SSID 通常包含在以下类型的 802.11 帧中：
- Beacon 帧：AP 定期广播的帧，包含 SSID、BSSID、信道等信息。
- Probe Request 帧：STA（客户端）发送的帧，用于发现周围的 AP。
- Probe Response 帧：AP 对 Probe Request 的响应，包含 SSID、BSSID、信道等信息。
- Association Request 帧：STA 发送的帧，用于请求与 AP 关联。
- Association Response 帧：AP 对 Association Request 的响应，确认关联请求。
在 Wireshark 中，可以通过以下过滤器分别查看这些帧：
- Beacon 帧：wlan.fc.type_subtype == 0x08
- Probe Request 帧：wlan.fc.type_subtype == 0x04
- Probe Response 帧：wlan.fc.type_subtype == 0x05
- Association Request 帧：wlan.fc.type_subtype == 0x00
- Association Response 帧：wlan.fc.type_subtype == 0x01

### 3.扩展：如何分析出一个指定手机在抓包时间窗口内在手机端的无线网络列表可以看到哪些SSID？这台手机尝试连接了哪些SSID？最终加入了哪些SSID？
- 分析可见SSID列表
使用过滤器 wlan.fc.type_subtype == 0x08 来过滤Beacon帧。
查看过滤后的数据包，提取 wlan.ssid 字段，这些就是在手机端的无线网络列表中可以看到的SSID。
- 分析尝试连接的SSID
使用过滤器 wlan.fc.type_subtype == 0x0b 来过滤Authentication帧。
使用过滤器 wlan.fc.type_subtype == 0x00 来过滤Association Request帧。
在过滤后的数据包中，提取 wlan.ssid 字段，这些就是手机尝试连接的SSID。
- 确定最终加入的SSID
检查四次握手（EAPOL帧）：使用过滤器 eapol 来过滤EAPOL帧，查看是否有成功的四次握手过程。
检查DHCP流程：使用过滤器 bootp 来过滤DHCP数据包，查看是否有成功的IP地址获取过程。
通过结合EAPOL帧和DHCP帧的信息，可以确定手机最终加入的SSID。