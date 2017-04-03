I found a way to control desktop remotely. Bye bye HDMI port!

On both laptop and Jetson Car:
```
sudo apt-get install x11vnc
```

From laptop:
```
ssh ubuntu@tegra-ubuntu -L 5900:localhost:5900 "x11vnc -display :0 -noxdamage"
```
where:
`ubuntu@tegra-ubuntu`: your computer name and address


From Laptop, install any VNC Viewer (I used gtkVNCViewer and connect to remote through port :5900)
