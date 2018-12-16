Welcome to the all-in-one-robot wiki!

Step 1: setup goolge assistant with this tutorial:
https://pimylifeup.com/raspberry-pi-google-assistant/

usefull commands for linux:
----------------------------------------
find a program and stop it:

`ps aux | grep voicecommand`
`kill <process ID>`

sudo systemctl enable assistant.service
sudo systemctl start assistant.service
sudo systemctl status assistant.service

How to create a service:
sudo nano /lib/systemd/system/assistant.service

[Unit]
Description=Google Assistant
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
ExecStart=/bin/bash /home/pi/start_assistant.sh
Restart=on-abort
User=pi
Group=pi

[Install]
WantedBy=multi-user.target