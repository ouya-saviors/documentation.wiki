Take a screenshot via `adb`:

```
adb shell screencap -p | perl -pe 's/\x0D\x0A/\x0A/g' > "ouya-`date --rfc-3339=seconds`.png"
```