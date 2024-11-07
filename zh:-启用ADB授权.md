为了方便用户连接到Redroid，本容器镜像默认未启用ADB授权验证（即“是否允许ADB调试”授权验证窗口），能连接到宿主机的任意设备都将能访问到Redroid容器。同时由于Redroid需要调用宿主GPU硬件加速，安卓容器在启动时附加了特权模式（--privileged），但这会导致在未授权访问下遭到恶意提权攻击。

**因此，强烈建议你在首次正常启动容器后，立即启用ADB授权验证以提高安全性，尤其是想把容器投放到公网进行随时随地远程访问的用户。**

将公钥复制到`/data/misc/adb/adb_keys`后重启容器即可开启adb验证：
```bash
sudo docker cp ~/.android/adbkey.pub <容器名>:/data/misc/adb/adb_keys
```