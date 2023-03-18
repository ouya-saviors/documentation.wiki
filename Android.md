The OUYA runs *Android 4.1* (Jelly Bean) with API level 16

# Linux
Underlying Linux kernel of latest firmware 1.2.1427:
```
shell@android:/ $ uname -a
Linux localhost 3.1.10-gd1a8ddd #1 SMP PREEMPT Fri Dec 12 09:29:37 PST 2014 armv7l GNU/Linux
```

## Kernel modules
```
shell@android:/ $ lsmod
bcmdhd 400270 0 - Live 0x00000000
cfg80211 179175 1 bcmdhd, Live 0x00000000
inv_mpu_ak8975 3937 0 - Live 0x00000000
inv_mpu_kxtf9 6865 0 - Live 0x00000000
mpu3050 36222 2 inv_mpu_ak8975,inv_mpu_kxtf9, Live 0x00000000
```