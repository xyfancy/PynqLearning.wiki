**1.WIFI模块型号**

由于Pynq例程中提供了USB_WIFI的例子,所以选择使用USB_WIFI。其中Pynq自带USB_WIFI的实现可参考板子文件系统下`/home/xilinx/pynq/lib/usb_wifi.py`。

从易用性的角度考虑,实现时使用的是EDUP树莓派专用的WIFI模块(EP-N8508GS,免驱)。

**2.配置WIFI模块**

* 将WIFI模块插入板上USB HOST上,连接板上串口,使用minicom进入终端

* 启动成功后,在终端中输入

       xilinx@pynq:~$ lsusb

    查看是否正确识别,如果识别成功会有以下信息

    > Realtek Semiconductor Corp. RTL8188CUS 802.11n WLAN Adapter

* 在终端输入

        xilinx@pynq:~$ iwconfig

    查看端口名,端口名为`wlxe84e062026c6`

* 参考`usb_wifi.py`编写脚本文件配置WIFI模块
    
        xilinx@pynq:~$ sudo vi wifi_init.sh
    
    输入`i`进行编辑,在wifi_init.sh中写入以下内容:

        # 重命名
        ip link set wlxe84e062026c6 name wlan0
        # 启动网卡
        ip link set wlan0 up
        # 使用wpa_supplicant设置无线网卡
        wpa_supplicant -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -B
        # 设置IPV4地址
        ifconfig wlan0 inet
        # 主动DHCP
        dhclient wlan0 -v

    输入`esc`,输入`:wq`保存并退出

    给与脚本执行权限

         xilinx@pynq:~$ sudo chmod +x wifi_init.sh

* 编写wpa_supplicant配置文件

        xilinx@pynq:~$ sudo vi /etc/wpa_supplicant/wpa_supplicant.conf
    
    输入`i`进行编辑,在wpa_supplicant.conf中写入以下内容:

        ctrl_interface=/var/run/wpa_supplicant                                                                                               
        update_config=1                                                                                                                      
        network={                                                                                                                            
            proto=WPA2                                                                                                                   
            ssid="your_ssid"                                                                                                                
            key_mgmt=WPA-PSK                                                                                                             
            psk="your_password"                                                                                                              
        }  

    输入`esc`,输入`:wq`保存并退出

* 运行脚本,启动wifi模块

         xilinx@pynq:~$ sudo ./wifi_init.sh

* 参看相应信息

        xilinx@pynq:~$ ifconfig

  能查到`wlan0`的IP地址和相关信息

* 设置开机启动

        xilinx@pynq:~$ sudo vi /etc/rc.local 
   
    输入`i`进行编辑,在rc.local中写入以下内容:    
            
        /home/xilinx/wifi_init.sh
 
    输入`esc`,输入`:wq`保存并退出

* 重启并查看是否有效

        xilinx@pynq:~$ sudo reboot 

    根据ip,在浏览器输入xxx.xxxx.xxx.xx:9090,访问Jupyter Notebook









