This board is the latest release from Sparkfun so the the firmaware installation on ROS website is outdated.

1. On host computer (not Jetson TK1), install latest `Arduino 1.8.1` (https://www.arduino.cc/en/Guide/Linux)

2. Install **Arduino SAMD Board** by searching "SAMD" in **Tools > Boards > Board Manager**
![](https://cdn.sparkfun.com/assets/learn_tutorials/5/6/7/arduino-samd-install.png)

3. Install SparkFun Board Definition: 
   * Go to **Files > Preferences** 
   * Find **Additional Board Manager URLs** and add the following: 
   ```shell
https://raw.githubusercontent.com/sparkfun/Arduino_Boards/master/IDE_Board_Manager/package_sparkfun_index.json
   ```

4. Go back to **Board Manager** again, then install **SparkFun SAMD Boards** by searching **SAMD** keyword
5. Select default Board as `SparkFun 9DoF Razor IMU M0` in **Tools > Boards**
6. Plug the IMU into the computer, then select **Sparkfun 9DoF Razor IMU M0** port in **Tools > Ports**
7. Install Sparkfun Razor IMU Libraries by adding this [file](https://github.com/sparkfun/SparkFun_MPU-9250-DMP_Arduino_Library/archive/master.zip) in  **Sketch > Include Library > Add .ZIP Library...**
8. Install SparkFun Razor IMU Firmware:
   * Download Firmware [here](https://cdn.sparkfun.com/assets/learn_tutorials/5/6/7/_9DoF_Razor_M0_Firmware-v1.0.0.zip)
   * Open `.ino` file in _9Dof... directory.
   * Click compile button.


*Reference*
```
https://learn.sparkfun.com/tutorials/9dof-razor-imu-m0-hookup-guide
```
