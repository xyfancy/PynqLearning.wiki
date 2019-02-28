### 一、WIFI模块型号选择

由于Pynq例程中提供了USB_WIFI的例子,所以选择使用USB_WIFI。其中Pynq自带USB_WIFI的实现可参考板子文件系统下`/home/xilinx/pynq/lib/usb_wifi.py`。

从易用性的角度考虑,实现时使用的是EDUP树莓派专用的WIFI模块(EP-N8508GS,免驱)。

### 二、插上无线网卡，检查是否正确识别

本教程中使用的EDUP树莓派专用的WIFI模块(EP-N8508GS,免驱)，插入无线网卡

输入`lsusb`，出现如下信息，表明能正确识别
```
Bus 001 Device 002: ID 0bda:8176 Realtek Semiconductor Corp. RTL8188CUS 802.11n WLAN Adapter
```
再输入`iwconfig`，查看网络接口名,如下。
```
wlxe84e065f6521  no wireless extensions.
```
### 三、修改网络配置文件

编辑网络接口配置文件
`sudo vi /etc/network/interfaces`
输入`i`进行编辑，输入以下内容：
```
auto wlan0 
allow-hotplug wlan0
iface wlan0 inet dhcp
```
输入`esc`,输入`:wq`保存并退出

### 四、编写wpa_supplicant配置文件

编写wpa_supplicant配置文件
```
sudo vi /etc/wpa_supplicant/wpa_supplicant.conf
```
输入`i`进行编辑，根据要连接的WIFI，输入以下内容：
```
  ctrl_interface=/var/run/wpa_supplicant                                                                                               
  update_config=1                                                                                                                      
  network={                                                                                                                            
      proto=WPA2                                                                                                                   
      ssid="your_ssid"                                                                                                                
      key_mgmt=WPA-PSK                                                                                                             
      psk="your_password"                                                                                                              
  }  
```
输入`esc`,输入`:wq`保存并退出

### 五、编写脚本文件配置WIFI模块

编辑脚本文件
```
sudo vi /home/xilinx/wifi_init.sh
```
输入`i`进行编辑，输入以下内容：
```
  # rename 
  ip link set wlxe84e065f6521  name wlan0

  # set up 
  ip link set wlan0 up

  # config
  wpa_supplicant -Dnl80211 -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -B

  # service restart
  service networking restart
```
输入`esc`,输入`:wq`保存并退出

给予可执行权限
```
sudo chmod +x /home/xilinx/wifi_init.sh
```

### 六、设置开机启动

编辑脚本文件
```
sudo vi /etc/rc.local 
```
输入`i`进行编辑，输入以下内容：
```
/home/xilinx/wifi_init.sh
```
输入`esc`,输入`:wq`保存并退出

重启看是否生效
```
sudo reboot 
```








