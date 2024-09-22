为了方便用户连接到Redroid，本容器镜像默认未启用ADB授权验证（即“是否允许ADB调试”授权验证窗口），能连接到宿主机的任意设备都将能访问到Redroid容器。同时由于Redroid需要调用宿主GPU硬件加速，安卓容器在启动时附加了特权模式（--privileged），但这会导致在未授权访问下遭到恶意提权攻击。

**因此，强烈建议你在首次正常启动容器后，立即启用ADB授权验证以提高安全性，尤其是想把容器投放到公网进行随时随地远程访问的用户。**

以下是开启ADB授权验证的方法：
1. 启动容器。
2. 使用`adb connect <ip地址>:5555`连接到容器。
3. 上传公钥: 
```bash
# Windows用户运行：
adb root
adb -s <ip地址>:5555 push %USERPROFILE%\.android\adbkey.pub /data/misc/adb/adb_keys
# Linux用户运行:
adb root
adb -s <ip地址>:5555 push ~/.android/adbkey.pub /data/misc/adb/adb_keys
```
4. 启用adb授权验证:  
重新创建容器，创建时添加额外参数：  
```bash
# 手动创建容器的用户在命令末尾添加ro.adb.secure=1即可:
docker run -d ... ro.adb.secure=1
# 使用docker-compose的用户在docker-compose.yml的command数组中取消注释 ro.adb.secure=1 行，随后docker-compose restart即可。
```
如果你使用`LineageOS版`，只需要将公钥复制到`/data/misc/adb/adb_keys`后重启容器即可。
```bash
sudo docker cp ~/.android/adbkey.pub <容器名>:/data/misc/adb/adb_keys
```