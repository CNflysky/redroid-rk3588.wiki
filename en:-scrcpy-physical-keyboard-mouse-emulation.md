You need the `uhid` kernel module loaded to do this.
```bash
sudo modprobe uhid
```
Enable `androidboot.redroid_enable_input_subsys` to emulate physical keyboard/mouse:
```bash
docker run -d -p 5555:5555 -v ~/redroid-data:/data --restart unless-stopped --name redroid --privileged cnflysky/redroid-rk3588:lineage-20 androidboot.redroid_height=1920 androidboot.redroid_width=1080 androidboot.redroid_enable_input_subsys=1
```
Then connect:
```bash
scrcpy --tcpip=<hostip>:5555 -KM
```  
*Note: Enable container input subsystem will share input device between container and host, this may cause problems. Suggest only enable on headless server.*