### 一、下载镜像

下载PYNQ-Z2-V2.2的镜像，镜像地址：http://www.tul.com.tw/download/pynq_z2_v2.2.img.zip
，V2.3和V2.4镜像发现出现iwconfig不能正确识别无线网卡端口号。

寻找不同版本镜像可以去官方github： https://github.com/Xilinx/PYNQ/releases


### 二、制作SD卡镜像

1. 插入SD卡，查看挂载结点

  ```
  dmesg
  ```
  该命令输出的最后部分会指出SD卡挂载的结点，如图中挂载的就是sdb

  ![dmesg](https://github.com/xyfancy/PynqLearning/blob/master/dmesg.png)

2. 解除挂载

  ```
  sudo umount /dev/sdb1 /dev/sdb2
  ```

3. 擦除SD卡第一扇区

  ```
  sudo dd if=/dev/zero of=/dev/sdb bs=1024 count=1
  ```

4. 创建分区

  ```
  sudo fdisk /dev/sdb
  ```
  在后续的命令行中依次输入下列命令:
  * m：获取帮助
  * n：创建新分区1，在Last sector中输入+100M，其他的保持默认。
  * n：创建新分区2，全部保持默认。
  * w：写入分区表，保存并退出。

  ![fdisk](https://github.com/xyfancy/PynqLearning/blob/master/fdisk.png)

5. 格式化分区

    ```
    sudo mkfs.vfat -F 32 -n boot /dev/sdb1
    sudo mkfs.ext4 -L root /dev/sdb2
    ```

6. 将镜像写入SD卡

    ```
    sudo dd bs=4M if=pynq_z2_image_2018_04_24.img of=/dev/sdb
    ```



