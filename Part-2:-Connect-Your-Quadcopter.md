# Step 1: Setting Up Drone with BetaFlight

`Estimated time: 30-45 minutes.`

## What is BetaFlight?

[BetaFlight](https://betaflight.com/) is a free, open-source program that runs on the flight controller of the drone, which is responsible for keeping the drone stable and flying the way you want it to.

Imagine the **flight controller** as the **brain of the drone** — and _BetaFlight_ is the software that tells the brain what to do.

With _BetaFlight_, you can:
- Set up your drone so it knows how to control the motors.
- Adjust how it flies, for example making it more stable or more agile.
- Choose flight modes, for example auto-leveling or full manual control.
- Connect a remote control so you can fly it yourself.

_BetaFlight_ is used because it gives a lot of control and customization, particularly for hobbyists building their own drones.

## Flashing Custom Configuration:

**1.0:** Before we begin it is vital to **remove the propellers**. 

> [!CAUTION]
> Remove the propellers! Failure to do so may result in fingers getting chopped off when verifying motor direction.

**1.1:** Connect the drone to the Motion Studio PC by plugging the USB-C cable into the flight controller of the drone you just finished building and setting up.

**1.2:** Open BetaFlight by going on Desktop > double clicking on the icon shown below.

<p align="center">
<img width="300"  alt="BetaFlight Image 1" src="https://repository-images.githubusercontent.com/37060852/8fb9bb80-95a4-11e9-8414-c54a38e395c1">
</p>

**1.3:** With BetaFlight open, click on the command line interface tab, as represented by the red circle.

<p align="center">
<img width="800"  alt="BetaFlight Image 1" src="https://github.com/cornellmotionstudio/QuadPopUp/blob/master/images/BF1.png">
</p>

**1.4:** With the command-line interface open, select the *Load from file* option, and load the file in the **Desktop > Quad PopUp > *PopUp_BF_Config.txt***. 

<p align="center">
<img width="800"  alt="BetaFlight Image 2" src="https://github.com/cornellmotionstudio/QuadPopUp/blob/master/images/BF2.png">
</p>

<!--- <p align="center">
<img width="800"  alt="BetaFlight Image 3" src="https://github.com/cornellmotionstudio/QuadPopUp/blob/master/images/BF3.png">
</p>--->

> [!NOTE] 
> If the file is not in specified folder, it can be downloaded from [here](https://downgit.github.io/#/home?url=https://github.com/cornellmotionstudio/QuadPopUp/blob/master/PopUp_BF_Config.txt)

**1.5:** At the prompt as shown below, press execute to load the custom configuration onto the flight controller. This will load the custom-configured file onto the drone's flight controller and configure the receiver to understand the controller along with the tune on the drone to ensure it works well with the gimbal.

<p align="center">
<img width="800"  alt="BetaFlight Image 4" src="https://github.com/cornellmotionstudio/QuadPopUp/blob/master/images/BF4.png">
</p> 

> [!NOTE]
> A BetaFlight configuration file is a text file containing a full snapshot of how your drone is set up, so you can load it again later, copy it to another drone, or share it with others. This file was tuned by the Drone Squad given the specific drone you are building for performance and stability.

## Verifying Receiver and Transmitter Can Communicate

**1.6:** Once the program is flashed, the functionality of the receiver can be verified. First, turn on the remote controller (transmitter) by holding down the power button and pressing another button at the text prompt. Then, plug a battery into the drone while it is still connected to the BetaFlight configurator. Moving the controller should now change the position of the drone on the screen as in the image b elow.

<p align="center">
<img width="800"  alt="BetaFlight Image 5" src="https://github.com/cornellmotionstudio/QuadPopUp/blob/master/images/BF5.png">
</p>

### Verifying Proper Motor Direction

> [!CAUTION]
> Double-check propellers are **removed**. Failure to do so may result in loss of fingers.

**1.7:** Enter the motor menu as shown in the image above, pressing on the *Motor Direction* button and proceeding with the steps. Feel free to use your finger to gently determine the direction of the motor. Without the proper motor direction the drone will not be able to fly correctly as intended.

<p align="center">
<img width="800"  alt="BetaFlight Image 6" src="https://github.com/cornellmotionstudio/QuadPopUp/blob/master/images/BF6.png">
</p>

<p align="center">
<img width="800"  alt="BetaFlight Image 7" src="https://github.com/cornellmotionstudio/QuadPopUp/blob/master/images/BF7.png">
</p>

# Step 2: Connection Check: RX and RC 
`Estimated time: 15 minutes.`

<!---- Connect drone to radio--->
<!---- Verify the drone's radio is receiving signals in BetaFlight--->

<!----**Connection Check**--->
__2.1:__ **Plug your drone to battery** (and ensure the battery switch is turned to green) and turn on the radio controller.

__2.2:__ Press the `SYS` key on your Radio (Older radios with only one Menu key will need to long-press the `Menu` key)

__2.3:__ Select `ExpressLRS` from the tools menu and press enter to load it.

__2.4:__ A `C` in the top right corner should be visible indicating the transmitter and receiver are connected and communicating. Additionally, the reciever will be solid green if a connection is made.
- If there is no connection, ensure that the binding phrase for the controller and transmitter are the same. Additionally, ensure `Model Match` is enabled on both devices with the same ID.

<img src="https://www.expresslrs.org/assets/images/tx-internalLuaCheck.jpg" width="46%" height="46%">
<img src="https://github.com/user-attachments/assets/9dfe48b3-a542-4b0f-8bf8-16938e4c8665" width="40%" height="40%">

# Step 3: Attaching the Propellors

__3.1__ Attach the propellers as shown in the image below

> [!CAUTION]
> Only attach the propellers once you're **completely done** with your build. If making any changes to your drone, remove them before making changes.
* Using the nuts provided with the motor kit, attach a propeller to each motor. Ensure they are facing the right direction. You'll know it's in the right direction when the sharp parts of the propellers all face the same way (clockwise or counterclockwise). 

<img src="https://github.com/user-attachments/assets/567128ba-f035-48df-bb62-d51a818542f3" width="800">

* All four propellors should be the same general shape (2 will be rotated the other direction), and hence, color. Different propellers will result in a malfunctioning drone.
* Ensure the **top of the propellor** (facing the air) is **concave** and NOT convex. 
* You may need to use a lot of pressure when tightening the propellors onto the motors. This is **normal**. You will know its fully tightened by ensuring that manually rotating the propellor with your finger also rotates the motor.

> [!TIP]
> After tightening the propellors, its good to **rerun a motor direction test** with the drone mounted on the gimbal and the red 3D printed drone-gimbal leveling tool in place. Ensure that you feel air thrusting from the bottom of the drone and not the top. 

# Step 4: Flying and Controlling the Drone!
By default, your drone controller interface is configured to be flown in either _Horizon_ or _Angle_ flight modes. In _Horizon_ flight mode, the IMU (gyroscope and accelerometer) are used to help the drone maintain a level flight. When the controller sticks are returned to the center position (except for throttle), the drone enters a level state. In _Angle_ flight mode, the IMU is once again used to help maintain a level flight. However, when the controller sticks are returned to the center position, the drone maintains its previous state rather than releveling. Experiment between the two and explore differences in behaviors. 

For safety purposes, please ensure your __propellers are securely screwed in and your gimbal ball is tightly mounted onto the stand__. Make sure you cannot move the motors without moving the propellors simultaneously.

> [!CAUTION]
> Stay safe while flying. Use the panic switch on your battery connection in case of an emergency. 

### Important Controller Buttons
<img src="https://github.com/user-attachments/assets/afaf0bf2-609d-46ec-87bc-6c60ad69a398" width="45%" height="45%"><br>
Important buttons on the controller to take note of. _SA_ is used as your arming switch (turns your drone motors on and off) and _SB_ is used as your mode switch. The _Left Gimbal_ and _Right Gimbal_ are used to maneuver the drone while in flight. The _On/Off_ button turns the drone on and off. It must be held for at least 3 seconds to turn on. 

### Controller-Drone Mapping
<img src="https://github.com/user-attachments/assets/86edd5a7-883e-4309-8a59-81d993f534a2" width="90%" height="90%"><br>
A controller to drone position mapping diagram. Note how each stick controls each axis and degree of freedom on the drone. The left stick controls the throttle and yaw of the drone while the right stick controls the pitch and roll of the drone. More specific behavior is dependent on your drone's flight mode.

### Flying the Drone

__4.0:__ Disconnect USB and turn the battery switch off. Once fully off, repower the drone using the battery switch ensuring the USB cable is disconnected.

__4.1:__ Ensure your drone is in a level position on the gimbal prior to flying. Use the red 3D-printed drone-gimbal leveling tool to level the drone temporarily. For reference, the battery connector side is the back of your drone. Use the 3D printed leveling tool to help keep the drone initially level.

__4.2:__ Power on your RC controller by holding the _On/Off_ button for at least 3 seconds. The controller will start talking and light up once turned on. 

__4.3:__ Select your mode using the __SB__ Position Switch which has three possible positions. If the switch is pushed all the way to the back, your drone will be in _Angle_ mode. If the switch is pushed to the middle state, your drone will be in _Horizon_ mode. If it is pushed all the way to the front, the previously used mode will be maintained.

__4.4:__ Pull the throttle stick all the way down and then push down on the __SA__ Self-Locking Switch. The drone's propellors should start spinning at a low speed.

__4.5:__ Push the throttle stick up until the drone has enough thrust to self-level. Remove the red 3D-printed drone-gimbal leveling tool now. 

__4.6:__ Experiment with controls and see how the drone reacts! A controller-drone mapping is shown in the sections above for help.

## Extra: An Introduction to PID and BetaFlight

![Quadcopter Aerodynamics](https://media.licdn.com/dms/image/v2/D5612AQGXkKWpD_gnHA/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1691307198694?e=1747267200&v=beta&t=1klgtCi5eeGGqnyXNlCzf5G1b6DbZIeh5YoUZuQ68tc)

On your quadcopter, every aspect of flight dynamics is controlled by a PID controller internal to the flight controller. This is an algorithm which is responsible for reacting to stick inputs and keeping the quadcopter stable using sensor measurements from gyroscopes and accelerometers. It corrects for error over time and provides a closed loop control system for the quadcopter to fly optimally. 

The "PIDs" are a set of tuning parameters that affect the operation of the PID controller. There is no one standard PID setting on every quadcopter, as the physical construction of every drone is unique and has different flight dynamics. For the purpose of this activity, we have provided a standard PID tuning that works generally well on this frame. In other drones, some trial and error is required to find the best performing PID settings.

The overall goal of the PID controller is to bring the quadcopter's rotation rate in all three axes to the rate that you are controlling with your stick. An error is computed from the difference between the target rotation rate and the actual one measured by sensors, and the controller tries to minimize as much error as possible. An overview o

### PID Parameters

#### P (Proportional)
The proportional term controls how strongly the quadcopter reacts to deviations from the target angle or rotation rate. If it’s too low, the quadcopter will respond sluggishly and be hard to stabilize. If it’s too high, it may become unstable and start to oscillate rapidly due to overcorrection.

#### I (Integral)
The integral term addresses small, persistent errors over time. A low I value can lead to slow drifting, while a high I value might cause the quadcopter to oscillate at a lower frequency as it overcompensates for accumulated error.

#### D (Derivative)
The derivative term enhances stability by reacting to how quickly the error is changing. If the error is decreasing rapidly, the D term reduces the correction effort to prevent overshooting and helps the quadcopter settle smoothly.

All three parameters are combined in a PID computation algorithm on the quadcopter to minimize as much error between target and actual rotation rates. The figure below shows a high level diagram of how all three parameters contribute to a closed loop control system on the quadcopter.

<img src="https://oscarliang.com/wp-content/uploads/2013/10/PID-quadcopter.jpg" width="70%" height="70%"><br>

### Tuning PID on BetaFlight
![image](https://github.com/user-attachments/assets/d7f382e0-8bd4-40e3-9fa1-8bcf3e7e5e56)
BetaFlight contains the ability to tune PID parameters through software. We encourage you to experiment with different PID values and with the sliders to see how the quadcopter adjusts to different tuning settings. Hovering over the question marks next to each slider provides a short explanation of how changing each parameter will affect flight dynamics. 

# Troubleshooting

What to do if...

**Drone doesn’t power on**

-  Ensure the battery is connected properly and fully charged
- Check the power switch on the drone 
- Verify USB connection to the computer or battery source if using USB power

**Drone is connected, but motors won't spin**

- Confirm that the ESCs are properly calibrated
- Check that the transmitter and receiver are correctly paired
- Make sure the props are not stuck or blocked
- Double-check the firmware has been uploaded successfully

**Drone not responding after USB connection**

- Unplug the USB cable, turn the RC controller and drone OFF, then turn both ON again before reconnecting
- Close all other apps using the USB port
- Reconnect the USB and restart the calibration process if needed