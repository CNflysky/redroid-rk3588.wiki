**注意：使用此方法并不能通过SafetyNet和CTS测试。高安全性应用例如奈飞等，仍然无法出现在商店列表。**

首次启动Redroid后，你会发现无法登录使用谷歌商店，提示未通过Google Play保护机制认证。你可以通过以下方式自助注册以通过认证：

1. 通过 `adb connect` 命令远程连接到Redroid容器的ADB后执行：

```bash
# 切换adb守护进程至root
adb root
# 打开Redroid容器的Shell控制台
adb shell
# 在控制台中执行以下命令获取Google 服务框架 Android ID
sqlite3 /data/user/$(cmd activity get-current-user)/*/*/gservices.db \
    "select * from main where name = \"android_id\";"
```

2. 此时你会得到类似于 `android_id|4525296753567226663` 的字符串，复制`|`后面的数串保留备用。
2. 打开[此链接](https://www.google.com/android/uncertified)，登录你的谷歌账号，在网页中填写你刚才复制的数串提交即可。
2. 等待至少10分钟（多则一天）后重启容器，再次尝试登录谷歌商店，即可正常使用。