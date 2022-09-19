# Manually start the launcher
OUYA:

```
adb shell
am start -n tv.ouya.console/.launcher.home.HomeActivity
```

OUYA Everywhere:
```
adb shell
am start -n tv.ouya.console/tv.ouya.console.launcher.OverlayMenuActivity
```