# 实验三:无线接入网入侵与防御
## 实验任务
完成实验Evil Twin
## 实验内容

**确认网卡是否支持AP模式**
```bash
iw list
```
![](./img/确定支持ap模式.png)

**安装AP配置管理工具和dnsmasq服务器**
```bash
# 安装AP配置管理⼯具：hostapd 和 简易DNS&DHCP服务器：dnsmasq
apt-get update && apt-get install -y hostapd dnsmasq
```
![](./img/安装ap配置包.png)
![](./img/查看版本号.png)

**配置/etc/hostapd/hostapd.conf文件后进行备份**
```
设置的ssid是MarsMrx_joke;
password = JokePassword;
channel = 6
加密协议是WPA-PSK;
```
![](./img/编辑hostapd.png)

**配置dnsmasq.conf文件**
```bash
cat << EOF > /etc/dnsmasq.conf
log-facility=/var/log/dnsmasq.log
#address=/#/10.10.10.1
#address=/google.com/10.10.10.1
interface=wlan0
dhcp-range=10.10.10.10,10.10.10.250,12h
dhcp-option=3,10.10.10.1
dhcp-option=6,10.10.10.1
#no-resolv
log-queries
EOF
```
![](./img/配置dnsmasq.png)

**启动dnsmasq服务,w无线网卡并配置防火墙**
```bash
# 启动dnsmasq服务
service dnsmasq start
# 启⽤⽆线⽹卡
ifconfig wlan0 up
ifconfig wlan0 10.10.10.1/24
#配置防火墙
iptables -t nat -F
iptables -F
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
iptables -A FORWARD -i wlan0 -o eth0 -j ACCEPT
```
![](./img/启用dnsmasq服务和无线网卡.png)
![](./img/配置防火墙.png)

**开启Linux内核ipv4数据转发**
```bash
echo '1' > /proc/sys/net/ipv4/ip_forward
```
![](./img/开启转发模式.png)

**启动hostapd调试模式并进行抓包,同时使用手机进行连接**
```bash
# 启动hostapd（调试模式启动）
hostapd -d /etc/hostapd/hostapd.conf
# ⽤抓包器开始对桥接⽹卡mitm进⾏抓包
tcpdump -i wlan0 -w wlan0.pcap
```
![](./img/启动调试模式.png)
![](./img/连接wifi.jpg)
![](./img/进行抓包.png)

**分析抓包结果**
使用wireshark分析wlan0.pacp包并过滤出DNS数据包
![](./img/查看dns数据包.png)