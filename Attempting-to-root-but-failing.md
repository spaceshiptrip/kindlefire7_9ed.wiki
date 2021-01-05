Make sure to have the kindle installed and have the permissions set so you can do shit with it.

**Reminder** This is for FireOS 7.  You'll have an easier time rooting things with FireOS 6.  They seemed to have "fixed the glitch" that allows for easy software root.

1. Developer mode
1. USB
1. Additional USB Settings --> File Transfer
1. Default USB Settings --> File Transfer

I'm not sure about the last 2 


Install ADB tools on linux box:
```
sudo apt install python3 python3-serial android-tools-adb android-tools-fastboot

#root device
adb push files/arm/mtk-su /data/local/tmp/
adb shell
cd /data/local/tmp
chmod 755 mtk-su
./mtk-su
```


