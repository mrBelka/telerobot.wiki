Загрузить ОС на Raspberry

```
cd /boot/firmware
sudo nano config.txt
```

добавить
```
[pi4]
arm_freq=2100
gpu_freq=750
over_voltage=6
arm_boost=1
```