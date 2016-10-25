This example assumes arduino-1.6.12 is the current version. Change file names and paths as required.

Download the Arduino IDE from [arduino.cc](http://arduino.cc/en/Main/Software).

If you are doing this the first time...
```
sudo usermod -aG dialout YOUR_LOGIN_NAME
```
That gives you permissions for serial.

Firefox, and other browsers will normally place the package in ~/Downloads.

Type or copy and paste the following single line into a shell terminal, change file names and paths as required:

```
(sudo mkdir -p /opt && cd ~/Downloads && tar -xvf arduino-1.6.12.tar.xz && sudo mv arduino-1.6.12 /opt) && (cd /opt && sudo ln -s arduino-1.6.12 Arduino && cd Arduino && sh ./install.sh)
```

Click the icon that appears on your desktop and configure for the supported boards. if you are supporting a new board, of course, install that too.

## IMPORTANT! Until a fix is found for Arduino AVR boards, install/downgrade the AVR package to 1.6.11. Versions newer than this do not compile all sketches properly due to bugs in the compiler.
