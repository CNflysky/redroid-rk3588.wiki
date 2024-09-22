In default container setup, the adb authentication(a.k.a "Allow Adb debugging" window) is not enabled. That means whoever can reach your host's adb port can connect container. This is a huge security risk since redroid container requires `--privileged` flag to run.

**YOU SHOULD NEVER EXPOSE ADB PORT TO PUBLIC NETWORK WITHOUT ADB AUTHENTICATION ENABLED.** Not even under the gunpoint.  
Follow these steps to enable ADB authentication:
1. Start container.
2. Connect to your container by `adb connect <ip>:<port>`.
3. Upload adb public key:
```bash
adb root
# For Windows users
adb push %USERPROFILE%\.android\adbkey.pub /data/misc/adb/adb_keys
# For Linux users
adb push ~/.android/adbkey.pub /data/misc/adb/adb_keys
```
4. Recreate container, adding flag `ro.adb.secure=1`:
```bash
docker run -d ... ro.adb.secure=1
# docker-compose user, uncomment line 25, then recreate container.
```
`LineageOS` build user, copy adb public key to `/data/misc/adb/adb_keys`, then restart container.
```bash
sudo docker cp ~/.android/adbkey.pub <containername>:/data/misc/adb/adb_keys
```