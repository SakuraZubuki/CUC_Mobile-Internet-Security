## 实验四：Scapy基础
---
## 实验任务
**必选：**
- 完成 ex-1.py 至 ex-6.py 的运行
- 完成 ex-1.py 至 ex-6.py 的代码功能描述及关键功能逐行注释说明
- 代码功能描述：请描述各脚本的输入及输出，以及整个脚本的功能
- 关键功能逐行注释说明：对于各脚本中的关键步骤，增加注释说明其功能和各参数含义
**拓展：**
- 选择 ex-7.py 至 ex-9.py 中的任意一个代码的运行
- 完成你选择代码功能描述及关键功能逐行注释说明，要求同上。
---
## 实验内容
### 1.ex-1
- 功能描述：
  - 输入:
命令行参数1:网络接口名称(如：wlan0)
命令行参数2:捕获数据包数量
  - 输出：
打印捕获到的数据包的摘要信息，包括源/目标IP、端口、协议等

捕获指定网络接口上的流量，并对捕获的数据包进行处理输出摘要信息
- 脚本：
```python
import sys
from scapy.all import *

# 定义一个处理数据包的函数，接收一个参数pkt（捕获到的数据包）
def PacketHandler(pkt):
    # 打印数据包的摘要信息，summary()方法返回数据包的基本信息
    print(pkt.summary())
    # 函数执行完毕后返回
    return

# 使用Scapy的sniff()函数捕获网络数据包
# iface参数指定捕获数据包的网络接口，通过命令行参数sys.argv[1]传入
# count参数指定捕获的数据包数量，通过命令行参数sys.argv[2]传入
# prn参数指定处理捕获到的数据包的函数，这里是PacketHandler函数
sniff(iface=sys.argv[1], count=int(sys.argv[2]), prn=PacketHandler)
```
![](./img/ex1.png)

### 2.ex-2
- 功能描述：
  - 输入：
    网络接口名称
    捕获数据包数量
  - 输出：
    对于是802.11数据包，打印摘要信息
    对于不是802.11数据包，打印“Not an 802.11 pkt”

网络数据包捕获脚本，用于捕获无线网络（802.11）数据包，并打印出这些数据包的摘要信息。

- 脚本：
```python
import sys
from scapy.all import *

# 定义一个处理数据包的函数，接收一个参数pkt（捕获到的数据包）
def PacketHandler(pkt):
    # 检查数据包是否包含802.11层（即是否是无线网络数据包）
    if pkt.haslayer(Dot11):
        # 如果是802.11数据包，打印数据包的摘要信息
        print(pkt.summary())
    else:
        # 如果不是802.11数据包，打印提示信息
        print("Not an 802.11 pkt")

# 使用Scapy的sniff()函数捕获网络数据包
# iface参数指定捕获数据包的网络接口，通过命令行参数sys.argv[1]传入
# count参数指定捕获的数据包数量，通过命令行参数sys.argv[2]传入
# prn参数指定处理捕获到的数据包的函数，这里是PacketHandler函数
sniff(iface=sys.argv[1], count=int(sys.argv[2]), prn=PacketHandler)
```
![](./img/ex2.png)

### 3.ex-3
- 功能描述：
  - 输入：
    网络接口名称
    捕获数据包数量
  - 输出：
    已发现设备总数
    设备mac地址
    设备发送801.11帧类型

使用Python和Scapy库的脚本，用于捕获无线网络数据包，并提取和记录设备的MAC地址。

- 脚本：
```python
import sys
from scapy.all import *
# 创建一个集合，用于存储已发现的设备MAC地址
devices = set()
# 定义一个处理数据包的函数，接收一个参数pkt（捕获到的数据包）
def PacketHandler(pkt):
    # 检查数据包是否包含802.11层（即是否是无线网络数据包）
    if pkt.haslayer(Dot11):
        # 获取数据包的Dot11层
        dot11_layer = pkt.getlayer(Dot11)
        # 检查数据包的源MAC地址是否存在，并且是否不在已发现的设备集合中
        if dot11_layer.addr2 and (dot11_layer.addr2 not in devices):
            # 将源MAC地址添加到已发现的设备集合中
            devices.add(dot11_layer.addr2)
            # 打印已发现的设备数量、源MAC地址和数据包的类型
            print(len(devices), dot11_layer.addr2, dot11_layer.payload.name)

# 使用Scapy的sniff()函数捕获网络数据包
# iface参数指定捕获数据包的网络接口，通过命令行参数sys.argv[1]传入
# count参数指定捕获的数据包数量，通过命令行参数sys.argv[2]传入
# prn参数指定处理捕获到的数据包的函数，这里是PacketHandler函数
sniff(iface=sys.argv[1], count=int(sys.argv[2]), prn=PacketHandler)
```
![](./img/ex3.png)

### ex-4
- 功能描述：
  - 输入：
    网络接口名称
    捕获数据包数量
  - 输出：
    发现无线网络总数
    AP的mac地址
    SSID值

用于捕获无线网络信标帧（Beacon Frames），并提取和记录无线网络的SSID

- 脚本：
```python
import sys
from scapy.all import *

# 创建一个集合，用于存储已发现的SSID
ssids = set()
# 定义一个处理数据包的函数，接收一个参数pkt（捕获到的数据包）
def PacketHandler(pkt):
    # 检查数据包是否包含Dot11Beacon层（即是否是无线网络信标帧）
    if pkt.haslayer(Dot11Beacon):
        temp = pkt
        while temp:
            # 获取数据包的Dot11Elt层
            temp = temp.getlayer(Dot11Elt)
            # 检查是否是SSID元素（ID=0）并且SSID不在已发现的集合中
            if temp and temp.ID == 0 and (temp.info not in ssids):
                # 将SSID添加到集合中
                ssids.add(temp.info)
                # 打印已发现的SSID数量、AP的MAC地址和SSID名称
                print(len(ssids), pkt.addr3, temp.info)
                break
            # 移动到下一个层
            temp = temp.payload

# 使用Scapy的sniff()函数捕获网络数据包
# iface参数指定捕获数据包的网络接口，通过命令行参数sys.argv[1]传入
# count参数指定捕获的数据包数量，通过命令行参数sys.argv[2]传入
# prn参数指定处理捕获到的数据包的函数，这里是PacketHandler函数
sniff(iface=sys.argv[1], count=int(sys.argv[2]), prn=PacketHandler)
```
![](./img/ex4.png)

### ex-5
- 功能描述：
  - 输入：
    网络接口名称
    捕获数据包数量
  - 输出：
    输出"New Probe Found"提示信息，包含客户端MAC地址和搜索的SSID
    输出完整的客户端探测请求表格，包含序号、客户端MAC和搜索的SSID

用于捕获无线网络中的探测请求帧（Probe Request Frames），并记录客户端设备的MAC地址和它们正在探测的SSID（网络名称）

- 脚本：
```python
import sys
from scapy.all import *

# 创建一个集合，用于存储已发现的SSID
ssids = set()

# 创建一个集合，用于存储已发现的客户端探测请求
clientprobes = set()

# 定义一个处理数据包的函数，接收一个参数pkt（捕获到的数据包）
def PacketHandler(pkt):
    # 检查数据包是否包含Dot11ProbeReq层（即是否是无线网络探测请求帧）
    if pkt.haslayer(Dot11ProbeReq):
        # 检查探测请求中的SSID信息是否非空
        if len(pkt.info) > 0:
            # 将客户端MAC地址和SSID组合成一个字符串
            testcase = str(pkt.addr2) + '---' + str(pkt.info)
            # 检查该探测请求是否已经在集合中
            if testcase not in clientprobes:
                # 将探测请求添加到集合中
                clientprobes.add(testcase)
                # 打印新发现的探测请求信息
                print("New Probe Found: " + str(pkt.addr2) + ' ' + str(pkt.info))
                # 打印客户端探测表的标题
                print("\n--------Client Probes Table------\n")
                counter = 1
                # 遍历所有捕获的探测请求
                for probe in clientprobes:
                    # 分割客户端MAC地址和SSID
                    [client, ssid] = probe.split('---')
                    # 打印探测请求信息
                    print(counter, client, ssid)
                    counter = counter + 1
                # 打印表格的底部
                print("\n---------------------------------\n")

# 使用Scapy的sniff()函数捕获网络数据包
# iface参数指定捕获数据包的网络接口，通过命令行参数sys.argv[1]传入
# count参数指定捕获的数据包数量，通过命令行参数sys.argv[2]传入
# prn参数指定处理捕获到的数据包的函数，这里是PacketHandler函数
sniff(iface=sys.argv[1], count=int(sys.argv[2]), prn=PacketHandler)
```
![](./img/ex5.png)

### ex-6
- 功能描述
  - 输入：
    网络接口名称
    捕获数据包数量
  - 输出：
    隐藏SSID的MAC地址
    隐藏SSID实际名称和BSSID
查找隐藏的SSID
- 脚本：
```python
# 从Scapy库中导入所有模块，Scapy是一个用于网络数据包处理的工具
from scapy.all import *

# 创建一个集合，用于存储已发现的隐藏SSID的接入点BSSID
hidden_ssid_aps = set()

# 定义一个处理数据包的函数，接收一个参数pkt（捕获到的数据包）
def PacketHandler(pkt):
    # 检查数据包是否包含Dot11Beacon层（即是否是无线网络信标帧）
    if pkt.haslayer(Dot11Beacon):
        # 检查信标帧中的SSID信息是否为空
        if not pkt.info:
            # 如果BSSID不在隐藏SSID的集合中
            if pkt.addr3 not in hidden_ssid_aps:
                # 将BSSID添加到隐藏SSID的集合中
                hidden_ssid_aps.add(pkt.addr3)
                # 打印发现的隐藏SSID接入点信息
                print("HIDDEN SSID Network Found! BSSID: ", str(pkt.addr3))
    # 检查数据包是否包含Dot11ProbeResp层（即是否是无线网络探测响应帧）
    elif pkt.haslayer(Dot11ProbeResp) and (pkt.addr3 in hidden_ssid_aps):
        # 打印隐藏SSID的实际名称和BSSID
        print("HIDDEN SSID Uncovered!", str(pkt.info), str(pkt.addr3))

# 使用Scapy的sniff()函数捕获网络数据包
# iface参数指定捕获数据包的网络接口，通过命令行参数sys.argv[1]传入
# count参数指定捕获的数据包数量，通过命令行参数sys.argv[2]传入
# prn参数指定处理捕获到的数据包的函数，这里是PacketHandler函数
sniff(iface=sys.argv[1], count=int(sys.argv[2]), prn=PacketHandler)
```
![](./img/ex6.png)

### ex-7
- 功能描述：
  - 输入： 
    命令行参数：指定一个包含SSID列表的文本文件路径。
    无线接口：代码中硬编码为wlan0mon，用于发送探测请求帧。
  - 输出：
    每次发送探测请求时，打印尝试的SSID名称。

实现为指定的SSID构造伪造的探测请求包，试图诱使周围的AP响应并暴露网络信息
- 脚本:
```python
import sys
from scapy.all import *
# 定义本地MAC地址（发送方MAC地址）
mymac = "aa:aa:aa:aa:aa:aa"

# 定义广播MAC地址（目标MAC地址）
brdmac = "ff:ff:ff:ff:ff:ff"

# 从命令行参数指定的文件中读取SSID列表
for ssid in open(sys.argv[1], 'r').readlines():
    # 构造无线探测请求帧
    # RadioTap：无线数据包的射频信息层
    # Dot11：无线数据链路层，type=0表示管理帧，subtype=4表示探测请求
    # addr1：目标MAC地址（广播地址）
    # addr2：源MAC地址（本地MAC地址）
    # addr3：发送方MAC地址（广播地址）
    # Dot11ProbeReq：探测请求帧
    # Dot11Elt：无线元素层，ID=0表示SSID，info为SSID名称
    # Dot11Elt：无线元素层，ID=1表示支持的数据速率
    # Dot11Elt：无线元素层，ID=3表示信道信息
    pkt = (
        RadioTap()
        / Dot11(type=0, subtype=4, addr1=brdmac, addr2=mymac, addr3=brdmac)
        / Dot11ProbeReq()
        / Dot11Elt(ID=0, info=ssid.strip())
        / Dot11Elt(ID=1, info="\x02\x04\x0b\x16")
        / Dot11Elt(ID=3, info="\x08")
    )
    # 打印尝试的SSID名称
    print("Trying SSID:", ssid.strip())
    # 发送构造好的探测请求帧
    # iface：指定发送接口
    # count：发送次数
    # inter：发送间隔（秒）
    sendp(pkt, iface="wlan0mon", count=3, inter=0.3)
```
![](./img/预编辑ssid.png)
![](./img/ex7.png)

### ex-8
- 功能描述：
  - 输入：pcap文件路径
  - 输出：发现的隐藏SSID

分析pcap包，发现隐藏的ssid  
- 脚本：
```python
# 从Scapy库中导入Dot11Elt和rdpcap函数
from scapy.all import Dot11Elt, rdpcap

# 设置Scapy的日志级别以避免不必要的警告信息
logging.getLogger("scapy.runtime").setLevel(logging.ERROR)

# 获取命令行参数中的PCAP文件路径
pcap = sys.argv[1]

# 检查PCAP文件是否存在
if not os.path.isfile(pcap):
    print('input file does not exist')
    exit(1)

# 创建一个集合，用于存储可能隐藏SSID的接入点BSSID
beacon_null = set()

# 创建一个集合，用于存储已发现的隐藏SSID
ssids_hidden = set()

# 读取PCAP文件中的所有数据包
pkts = rdpcap(pcap)

# 遍历每个数据包
for pkt in pkts:
    # 检查数据包是否包含Dot11Elt层
    if not pkt.haslayer(Dot11Elt):
        continue
    # 检查数据包是否是信标帧（subtype=8）
    if pkt.subtype == 8:
        # 获取Dot11Elt层的SSID信息
        ssid_info = pkt.getlayer(Dot11Elt).info.decode('utf-8').strip('\x00')
        # 如果SSID为空，认为这是一个可能隐藏SSID的接入点
        if ssid_info == '':
            beacon_null.add(pkt.addr3)
    # 检查数据包是否是探测响应帧（subtype=5）
    elif pkt.subtype == 5:
        # 如果BSSID在可能隐藏SSID的集合中
        if pkt.addr3 in beacon_null:
            # 获取Dot11Elt层的SSID信息
            ssid_info = pkt.getlayer(Dot11Elt).info.decode('utf-8')
            # 将BSSID和SSID组合成一个字符串并添加到集合中
            ssids_hidden.add(pkt.addr3 + '----' + ssid_info)

# 打印所有发现的隐藏SSID信息
for essid in ssids_hidden:
    print(essid)
```
![](./img/ex8.png)

### ex-9
- 功能描述：
  - 输入：pcap包
  - 输出：客户端搜索但是未被AP响应的SSID列表

别客户端发送的Probe Request帧和AP回复的Probe Response帧，检测“未得到响应的探测请求”

- 脚本：
```python
# 导入必要的模块
import os
import sys
from scapy.all import Dot11Elt, rdpcap

# 获取命令行参数中的PCAP文件路径
pcap = sys.argv[1]

# 检查PCAP文件是否存在
if not os.path.isfile(pcap):
    print('input file does not exist')
    exit(1)

# 读取PCAP文件中的所有数据包
pkts = rdpcap(pcap)

# 创建一个集合，用于存储所有SSID
ssids = set()

# 创建字典，用于存储客户端收到的探测响应
receive_response = {}

# 创建字典，用于存储客户端发送的探测请求
probe_request = {}

# 遍历每个数据包
for pkt in pkts:
    # 跳过不含有Dot11Elt层或者SSID为空的数据包
    if not pkt.haslayer(Dot11Elt) or pkt.getlayer(Dot11Elt).info.decode('utf-8', errors='ignore').strip('\x00') == '':
        continue
    
    # 处理探测响应帧（subtype=5）
    if pkt.subtype == 5:
        # 如果接收方地址不在receive_response字典中，创建一个空集合
        if pkt.addr1 not in receive_response:
            receive_response[pkt.addr1] = set()
        # 将SSID添加到接收响应的集合中
        receive_response[pkt.addr1].add(pkt.getlayer(Dot11Elt).info.decode('utf-8', errors='ignore'))
    
    # 处理探测请求帧（subtype=4）
    if pkt.subtype == 4:
        # 如果发送方地址不在probe_request字典中，创建一个空集合
        if pkt.addr2 not in probe_request:
            probe_request[pkt.addr2] = set()
        # 将SSID添加到发送请求的集合中
        probe_request[pkt.addr2].add(pkt.getlayer(Dot11Elt).info.decode('utf-8', errors='ignore'))

# 遍历所有接收到响应的MAC地址
for mac_addr in list(receive_response.keys()):
    # 如果该MAC地址同时存在于探测请求字典中，说明该客户端既发送了请求又收到了响应
    if mac_addr in probe_request:
        # 从探测请求字典中移除该MAC地址
        probe_request.pop(mac_addr)

# 输出所有未收到响应的探测请求SSID
for mac_addr in probe_request:
    for essid in probe_request[mac_addr]:
        print(essid)
```
![](./img/ex9.png)
