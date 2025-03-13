注意：宿主机需要uhid内核模块支持：
```bash
sudo modprobe uhid
```
欲使用scrcpy物理键鼠模拟，必须启用`androidboot.redroid_enable_input_subsys`:
```bash
docker run -d -p 5555:5555 -v ~/redroid-data:/data --restart unless-stopped --name redroid --privileged cnflysky/redroid-rk3588:lineage-20 androidboot.redroid_height=1920 androidboot.redroid_width=1080 androidboot.redroid_enable_input_subsys=1
```
随后在控制端使用`scrcpy --tcpip=<ip地址>:5555 -KM`连接容器即可。  
*注意：当启用该功能之后，容器会与宿主机共享输入设备，这可能会导致问题。建议仅在无头服务器上启用此功能。*