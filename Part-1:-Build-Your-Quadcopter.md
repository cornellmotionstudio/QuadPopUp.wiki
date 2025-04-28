# Step 1: Assembly (Base)

`Estimated time: 1 hour`

We'll begin by assembling the frame and attaching the motors[<sup>1</sup>](https://github.com/cornellmotionstudio/QuadPopUp/wiki/Part-1:-Build-Your-Quadcopter#additional-comments). You will need the following:

* **Frame Components:**
  
  * `1x` Bottom Plate

  * `1x` Top Plate

  * `4x` Guard Extensions

  * `2x` Guards

  * `4x` Propellers

  * `4x` Motors

  * `4x` Motor Caps 

* **Screws:**

  * `30x` M3x12 Hex Screws

  * `4x` M3x16 Hex Screws

  * `4x` M3x20 Hex Screws (flight stack mounting)

  * `8x` M3 Nuts (4 already embedded in frame, 4 in a separate box)

  * `4x` 30mm Standoffs

  * `6x` 20mm Standoffs (already embedded in guards)

* **Tools:**

  * `1x` 2.5mm Hex Driver
 
  * `1x` 2.0mm Hex Driver

  * `1x` 8mm Socket wrench

  * `4x` Zip ties

  * `1x` Wire cutter 

  * `1x` Tweezers


---
**Build Instructions**

**1.0** Before you begin, ensure you have your frame in the **correct orientation**: with six metal hex insets in the center facing UP (Fig. 1.0, LEFT).

<p align="center">
<img width="1200"  alt="Correct frame orientation" src="https://github.com/cornellmotionstudio/QuadPopUp/blob/master/images/instruction-images/FaceUpDown.jpg"><br/>
[Fig. 1.0]: Frame facing UP (left) and DOWN (right)
</p>


**1.1** Attach the guard extender, with the extruding piece sticking up & pointing in line with the frame. 

<p align="center">
<img width="300"  alt="frame01" src="https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/frame01.jpg"><br/>
[Fig. 1.1]
</p>

**1.2** Attach the motor to the frame (with the wires pointing along the arm)

<p align="center">
<img width="600" alt="MotorUp" src="https://github.com/cornellmotionstudio/QuadPopUp/blob/master/images/MotorUp.jpg"><br/>
[Fig 1.2]
</p>

**1.3** Screw in the guard extender and motor using `16x` `M3x12` hex screws (see photo for depth the screws should go). __Do NOT use the screws the motor came with__
> [!NOTE]  
> The images show two `M3x12` hex screws inserted for each motor BUT you should screw in **all four `M3x12` hex screws** for each motor!

<p align="center">
<img width="400" alt="frame03" src="https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/frame03.jpg">
<img width="400" alt="frame04" src="https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/frame04.jpg">
</p>

<p align="center">
<img width="200" alt="frame05" src="https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/frame05.jpg">
<img width="200" alt="frame06" src="https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/frame06.jpg"><br/>
[Fig 1.3]
</p>

**1.4** Repeat steps **1.1-1.3** for each motor.

---

# Step 2: Soldering motors onto the ESC
`Estimated time: 30 minutes to an hour.`

**Materials**

* `1x` Soldering Iron + Station

* `1x` Solder Fume Extractor

* `1x` ESC (Electronic Speed Controller)
  * To distinguish the ESC from the flight controller, the ESC has the **battery connector** mounted to it. **Route this battery connector through the hole on the bottom frame prior to soldering**.

<p align="center">
<img width="400" alt="frame05"src="https://github.com/user-attachments/assets/db7fed06-19b8-4a7e-b909-8518506bcfab" >
</p>

> [!CAUTION]
> Ensure you have short circuit prevention before you continue.

**Introduction to soldering station:**

<p align="center">
<img width="500" src="https://github.com/cornellmotionstudio/QuadPopUp/blob/master/images/solderingstation.png?raw=true">
</p>

> [!TIP]
> If you have no experience with soldering, [watch this quick guide](https://youtu.be/Qps9woUGkvI?si=3Lc_rLOdeL7FdJ1S).

**Soldering Precautions and Tips**
* Solder all three wires of each motor to the corresponding pads on the ESC; use the image below as a reference [<sup>2</sup>](https://github.com/cornellmotionstudio/QuadPopUp/wiki/Part-1:-Build-Your-Quadcopter#additional-comments)
* Note that the order of the three wires on each motor does not matter. You can change motor rotation direction in software later
* Make sure to tin (put a light coat of solder on) the ESC contact points and the wire to make soldering easier
* Solder temperature should be between 650-700 degrees Fahrenheit
* Turn on the ventilation fan before soldering. Don't get toxic fumes in your body!

**Building Instructions**

**2.0** Turn on the mounted solder fume extractor using the switch connected to its cable.

**2.1** Solder the motors to the Electronic Speed Controller (ESC) and battery connection.

Motors soldered onto the frame (LEFT) and annotated ESC to help you visualize the connections:

<p align="center">
<img  width="400" src="https://github.com/user-attachments/assets/3cec0956-73b2-4881-ad4c-32c19a6b1a98">
<img  width="350" src="https://github.com/cornellmotionstudio/QuadPopUp/blob/master/images/annotatedcontroller.png?raw=true">)
</p>


**2.2** After soldering 
* Perform [continuity testing](https://github.com/cornellmotionstudio/DylanDronev2/wiki/Continuity-Guide) on your soldered motors. This must be done almost every time connections are re-soldered onto the drone. **This is essential for safety and prevents short circuiting.**

> [!NOTE]  
> A continuity test is an essential electrical check in any electronics project. This procedure can help prevent damage to your drone and ensure safe operation. **TLDR; Motors beep when probes are on them, the battery doesn't.**

**2.3** Wire organization

* Using zip-ties, align and secure the motors wires __underneath__ the frame arm.

Screwing the motors underneath the frame arm:

<p align="center">
<img width="500" alt="frame06" src="https://github.com/user-attachments/assets/582d5e7c-efe8-45ca-9a25-2276e17d4b7c">
</p>

# Step 3: Mounting the ESC + flight controller stack

**Materials**
* `1x` Flight Controller
  * `1x` Connection wire between the ESC and flight controller

* `4x` M3x20 hex screws

* `4x` M3 nuts

**Building Instructions**

**3.1** Insert `4x` `M3x20` hex screws through the bottom of the base

**3.2** Mount the ESC through the previously inserted `M3x20` hex screws. Make sure the battery wires are routed through the rectangular hole on the base.

<p align="center">
<img  width="400" src="https://github.com/user-attachments/assets/8d073140-e8e5-4796-b4e8-16de66972ab5">
</p>

**3.3** Plug in the connection wire between the ESC and flight controller. Ensure the wire is pushed in tightly on both ends

**3.4** Mount the flight controller onto the `M3x20` hex screws. Make sure the arrow on the flight controller is opposite to the battery connector.

<p align="center">
<img  width="400"  src="https://github.com/user-attachments/assets/8eab9d39-1693-4ed7-bf44-7bb76db10d2b" width="300">
</p>

**3.5** Secure the entire stack using the 4 M3 hex nuts to secure the `4x` `M3x20` hex screws.

<p align="center">
<img width="400" src="https://github.com/user-attachments/assets/fb82588b-7010-4fe2-bca0-cf26cbd4dd2e" >
</p>

# Step 4: Attaching the gimbal mount

**Materials**

* `1x` 3D-printed gimbal ball holder 

* `1x` Metal gimbal ball

* `4x` M3x16 hex screws

* `4x` M3 nuts (already embedded in frame)

**Building Instructions**

**4.1** Insert the metal ball into the 3D-printed gimbal ball holder.

**4.2** Screw the metal ball and holder to the bottom of the base using `4x` `M3x10` screws.

<p align="center">
<img  width="400" src="https://raw.githubusercontent.com/cornellmotionstudio/QuadPopUp/5a666baae66ccb77a0b9fe206809e2d1d74c0dea/images/instruction-images/IMG_3383.jpeg">
</p>

# Step 5: Attaching the frame guards and top base
**Materials**
* `2x` TPU frame guards

* `1x` 3D-printed top base

* `4x` 30mm standoffs

* `6x` 20mm standoffs (already integrated into the frame)

* `10x` M3x12 screws

**Building Instructions**

**5.1** Screw in the `4x` 30mm standoffs to the bottom of the base using `4x` `M3x12` screws.

<p align="center">
<img  width="400"  src="https://github.com/user-attachments/assets/27d99e46-bf48-4095-9988-a09622771d6f">
</p>

**5.2** Insert `6x` 20mm standoffs into the empty holes on the bottom of the frame guards.

> [!NOTE]  
> This step might be already done for some of the kits.

<p align="center">
<img  width="400" src="https://github.com/user-attachments/assets/0007d0ed-4256-4fbd-85f8-60ff2a79b390">
</p>

**5.3** Insert the frame guards, aligning the inner 2 holes of the guards with the 30mm standoffs on the base of the drone.

**5.4** Secure the center of each frame guard using `2x` `M3x12` screws (1 for each side).

**5.5** Secure the edges of each frame guard using `4x` `M3x12` screws (2 for each side).

**5.6** Mount the top plate using `4x` `M3x12` screws.

**Your final drone should look like this (except without the propellors)!**

<p align="center">
<img  width="400" src="https://raw.githubusercontent.com/cornellmotionstudio/QuadPopUp/b18103d54de56a0ac783a3cedd11626bd571e049/images/instruction-images/IMG_3391.jpeg">
</p>

# Continuity Guide

## Materials Required
* Assembled Dylan

* Multimeter 

**What is a Continuity Test?**

A continuity test is a method of checking whether an electrical circuit is complete and allows current to flow. It's performed by applying a small voltage across two points in a circuit to see if there's a continuous path for electricity to flow through.

**Purpose**
* Detecting short circuits
* Verifying connections
* Troubleshooting by locating breaks in wiring or faulty hardware
* Safety check to ensure there aren't short circuits or component damage before powering up your drone

## Performing Continuity Testing on Drones
1. Ensure Dylan is **powered off** and disconnected from an power source.

2. Set up your multimeter: 

   a. Set your multimeter to continuity mode (often indicated by a sound wave symbol)

   b. Connect the black probe to the COM port and the red probe to the VΩ port. **This might have already been done for you. If so, proceed to step 3.**

3. Test the multimeter: Touch the probes together. If you hear a beep, you can move forward to the next step since you've confirmed continuity between the two probes.

![](https://www.wikihow.com/images/thumb/c/c6/Test-Continuity-with-a-Multimeter-Step-3.jpg/v4-460px-Test-Continuity-with-a-Multimeter-Step-3.jpg.webp)

*In this image, continuity is alternatively tested through a wire. This procedure is OK as well.*

4. Continue testing the continuity of your drone. Place the black probe on one side and the red on the other. Generally, it doesn't matter where your black or red probes are placed unless you're testing the battery.

   a. If you're testing the battery, you test the negative and positive ends. You shouldn't hear a beep. **If you hear a beep this means your board would short circuit once powered. Re-solder your battery until you no longer hear a beep when testing its continuity.** Check every positive and negative terminal of the power distribution board

   b. Check connections on the flight controller, especially ground pads

   c. Check the connection between your motor and the screws. If there is a beeping, it indicates continuity and you must loosen your screws to prevent the motor from overheating 

![](https://github.com/cornellmotionstudio/QuadPopUp/blob/master/continuity.png?raw=true)

**Note**
a. Always perform continuity tests before powering a newly built or **modified** drone.

b. Continue using the continuity test to verify solder joints and connections.

c. Check all critical points *even if they appear visually correct.*

# Additional Comments

0.1 The frames we'll be using are 3D printed! [Click here to learn more about the 3D printing process.](https://github.com/cornellmotionstudio/DIYDrone/wiki/Assembly)

0.2 The overall schematic, displaying all connections, is below. A schematic essentially visualizes how components of an electrical system are connected. In the pop-up, you will only be wiring the motors to the drone, which is a simpler process that won't require a full understanding of the schematic, however, we encourage you to explore our [full electric hardware page](https://github.com/cornellmotionstudio/DylanDronev2/wiki/Electrical-Hardware)!

![image](https://github.com/user-attachments/assets/fc785f7c-8345-427e-9e7e-5cd3cc469c08)





