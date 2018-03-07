**1.准备**

* SD卡（大于8GB）
* [映像](files.digilent.com/Products/PYNQ/pynq_z1_v2.1.img.zip)
* 网线

**2.配置网络**

先用网线连接板子和电脑，由于使用的是Ubuntu16.04LTS，所以先在终端输入`ifconfig`查看连接名称，此处显示为`enp7s0`（一般是eth0）.

输入`sudo gedit /etc/network/interfaces`，编辑相应文件(此处以名称enp7s0为例)，替换为

> auto lo enp7s0
>
> iface lo inet loopback
>
> iface enp7s0 inet static
>
>       address 192.168.2.1
>
>       netmask 255.255.255.0

最后输入`sudo /etc/init.d/networking restart`重启网络.

**3.启动网络编辑器**

在浏览器输入：http://192.168.2.99:9090
