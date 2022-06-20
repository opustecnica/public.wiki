## Install Plugin
1.  Download the latest 2.x plugin (v4) from https://github.com/volumio/volumio-plugins/tree/master/plugins/miscellanea/pirateaudio
2.  Copy to volumio ```scp -r ./pirateaudio volumio@volumio:/data/plugins/miscellanea/```
3.  Copy the ```config.json``` - ```cp /data/plugins/miscellanea/pirateaudio/config.json /data/configuration/miscellanea/pirateaudio/```
4.  Modify the ```config.json``` to use GPIO 24 for the Headset Amplifier
5.  Modify the ```install.sh``` file to install version 3 of the ```st7789``` - ```st7789==0.0.3```
6.  Set the service to start automatically: ```sudo systemctl enable pirateaudio```
7.  Check if working after a reboot:
```
sudo systemctl status pirateaudio
```


---
## Old Approach

* Follow instructions at https://github.com/Ax-LED/volumio-pirate-audio/
* Alter library install with
```
sudo pip install st7789==0.0.3
# latest version (4) doesn't work.
```
Also, to have the volume up button working, edit:
```
sudo nano /home/volumio/volumio-pirate-audio/display.py
```
and change lines 58/382/404
```
# line 58
BUTTONS = [5, 6, 16, 20]
# line 382
if pin == 20:  # Button Y
# line 404
for x in [5, 6, 16, 20]:
```
to
```
BUTTONS = [5, 6, 16, 20]
# and
if pin == 24:  # Button Y
# and
for x in [5, 6, 16, 24]:
```
* Also, insert appropriate sleep in ```/etc/rc.local```
```
sleep 60
/home/volumio/volumio-pirate-audio/boot.py &
sleep 10
/home/volumio/volumio-pirate-audio/display.py &
```
* Change menu from German to English
```
# line 80
 nav_array_name = ['Musikauswahl', 'Herunterfahren ?', 'Neustart Pi?']
# to
 nav_array_name = ['Music', 'Shutdown?', 'Reboot?'] 
```