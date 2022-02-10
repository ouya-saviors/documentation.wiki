# Permanent adb via network

Useful for developers. Survives reboots.

```
su
mount -orw,remount /system
echo service.adb.tcp.port=5555 >> /system/build.prop
mount -oro,remount /system
```

Taken from https://github.com/EldonMcGuinness/OUYA-ReRoot/blob/master/reroot/reroot.sh