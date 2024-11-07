In default container setup, the adb authentication(a.k.a "Allow Adb debugging" window) is not enabled. That means whoever can reach your host's adb port can connect container. This is a huge security risk since redroid container requires `--privileged` flag to run.

**YOU SHOULD NEVER EXPOSE ADB PORT TO PUBLIC NETWORK WITHOUT ADB AUTHENTICATION ENABLED.** Not even under the gunpoint.  
Copy adb public key to `/data/misc/adb/adb_keys`, then restart container to enable adb authentication:
```bash
sudo docker cp ~/.android/adbkey.pub <containername>:/data/misc/adb/adb_keys
```