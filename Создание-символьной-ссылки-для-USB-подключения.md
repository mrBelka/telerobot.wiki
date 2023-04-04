Перейти в каталог с правилами
```
cd /etc/udev/rules.d/

```
Ввести команду для получения параметров USB порта
```
udevadm info -a /dev/ttyUSB0
где /dev/ttyUSB0 - имя порта, к которому подключено устройство в данный момент
```
Необходимо найти параметры idProduct, idVendor, serial и заменить из в следующей строке
```
SUBSYSTEMS==”usb”, ATTR{idProduct}==”0042", ATTR{idVendor}==”2341", ATTRS{serial}==”8573031393635151F1A0",MODE=”777", SYMLINK+=”usb”
```
Параметр MODE задает права доступа, а SYMLINK - имя порта.  
Создать файл и добавить в него эту строку.
```
sudo nano usb-ports.rules
```
Перезагрузить
```
sudo service udev reload
sudo service udev restart
```