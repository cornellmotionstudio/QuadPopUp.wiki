# Time to Explore

> [!CAUTION]
> Ensure the drone is firmly attached to the gimbal.

**1. Radio Control (RC) Inputs and Stability**

1. One at a time, apply **roll, pitch and yaw** inputs and observe how the drone responds while constrained by the gimbal. 

> [!IMPORTANT]
>  If you need a refresher on which motion is which, check  [here](https://github.com/cornellmotionstudio/QuadPopUp/wiki/Part-2:-Connect-Your-Quadcopter#controller-drone-mapping).

2. How does the drone respond to **small vs. large control inputs**?


<!--- ## Guided Exploration --->

Once the drone is assembled and functional, students can engage in hands-on exploration to deepen their understanding of **quadcopter dynamics, control systems, sensor feedback, and stability**. The **gimbal setup**, with a **ball joint and a rod allowing movement along the z-axis**, provides a controlled way to observe how the drone responds to forces and control inputs without full free-flight.


<!--- - What else can you explore? --->
<!--- - What can we ask them to further understanding? --->



---

# Guided exploration: other suggestions!

#### 1. Gyroscope and Sensor Feedback in Betaflight
- See real-time data from the **gyroscope and other sensors in Betaflight**.
- Observe how tilting the drone affects **gyroscope and accelerometer readings**.
- Compare sensor data when the drone is **stationary vs. moving on the gimbal**.
- Test the response when the drone moves **up/down along the z-axis**.
- Explore how **vibrations from the motors** impact sensor accuracy.

#### 2. Motor Response and Thrust Effects
- Test **motor spin direction** and see how incorrect rotation affects stability.
- Gradually increase throttle and observe **how the gimbal reacts** to lift forces.
- Experiment with **different propeller orientations** and observe lift efficiency.
- Compare how different throttle levels affect **propeller rotational velocity and z-axis movement**.

#### 3. Radio Control (RC) Inputs and Stability on the Gimbal
- Verify that the radio is **properly mapped and responsive in Betaflight**.
- Apply **roll, pitch, and yaw inputs** and observe how the drone reacts while constrained.
- Compare how the **drone responds to small vs. large control inputs**.
- Observe **oscillations or unexpected drifts** and relate them to **PID tuning issues**.

#### 4. Resonance, Oscillations, and System Dynamics
- Observe how small, repeated inputs can lead to **oscillations in the gimbal**.
- Experiment with **different throttle levels** and look for resonance effects.
- Test how **damping (e.g., adding mass or friction to the gimbal)** affects stability.
- Investigate how **air resistance or external disturbances** influence movement.
- Explore how **PID tuning changes responsiveness** and affects (reduces or increases) unwanted oscillations.

#### 5. Short-Circuit Prevention and Power Safety
- Use a **smoke stopper** to test for short circuits before direct battery connection.
- Investigate **potential failure modes** in an improperly wired circuit.
- Check **voltage and current draw** to identify any power issues.
- Discuss safety measures for **handling LiPo batteries and electrical components**.

---

### What Can We Ask Them to Further Their Understanding?

#### 1. Gyroscope and Sensor Feedback
- *"What happens to the gyroscope readings when you tilt the drone in different directions?"*
- *"Why does the accelerometer show movement even when the drone isn’t flying?"*
  - Especially in the Z-axis
- *"How does movement along the z-axis affect sensor readings?"*
- *"How do external vibrations affect sensor accuracy and readings?"*

#### 2. Thrust and Lift Mechanics
- *"What happens when you increase throttle while the drone is constrained in z-motion?"*
- *"How does increasing or decreasing mass affect how the drone reacts?"*
- *"If the drone wobbles unpredictably, what could be causing it?"*
- *"Why do we use two clockwise and two counterclockwise propellers?"*

#### 3. RC Inputs and Control Behavior
- *"How does the gimbal allow you to test roll, pitch, and yaw without full flight?"*
- *"What control adjustments help stabilize the drone on the gimbal?"*
- *"What does each transmitter stick control, and how do these inputs translate to drone movement?"*
- *"If the drone doesn't respond correctly to a control input, what might be wrong?"*

#### 4. Oscillations and Stability
- *"Why might the drone oscillate when throttle is applied?"*
- *"What external factors (like air resistance or damping) influence stability?"*
- *"How could you modify the gimbal setup to reduce unwanted vibrations?"*
- *"If the drone drifts without input, what settings might need adjustment?"*

#### 5. Power and Safety Considerations
- *"Why do we use a smoke stopper when powering up for the first time?"*
- *"What are potential consequences of a short circuit in the ESC or flight controller?"*
- *"How can you verify that your wiring is correct before applying full power?"*

---

### Conclusion
By interacting with the drone in a **constrained but realistic way**, students will gain hands-on experience with **control dynamics, sensor feedback, flight stability, and power management** before attempting full free-flight. The **gimbal setup** provides a valuable **learning environment** to safely experiment with quadcopter control and behavior.