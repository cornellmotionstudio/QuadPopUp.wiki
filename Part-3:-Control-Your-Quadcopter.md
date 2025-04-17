# Time to Explore

> [!CAUTION]
> Ensure the drone is firmly attached to the gimbal.

Once the drone is assembled and functional, students can engage in hands-on exploration to deepen their understanding of **quadcopter dynamics, control systems, sensor feedback, and stability**. The **gimbal setup**, with a **ball joint and a rod allowing movement along the z-axis**, provides a controlled way to observe how the drone responds to forces and control inputs without full free-flight.

## 1. Radio Control (RC) Inputs and Stability

<!--- **1. Radio Control (RC) Inputs and Stability** --->

**1.1** Apply **roll, pitch**, and **yaw** inputs one at a time, and observe how the drone responds while constrained by the gimbal. If you need a refresher on which motion is which, check [here](https://github.com/cornellmotionstudio/QuadPopUp/wiki/Part-2:-Connect-Your-Quadcopter#controller-drone-mapping).

- Do you notice any oscillations or unexpected drift? Which direction seems the most/least stable? Do any axis tend to drift more or less than the others?

**1.2** How does the drone respond to **small vs. large control inputs**?

- Is there a difference in oscillation and drift now?

## 2. System Dynamics and Resonance


**2.1** Apply small, repeated inputs in a direction of your choice. What do you observe?

**2.2** Use the leveling tool to keep the drone steady. Begin with a low throttle setting, then gradually increase it in small steps. Do you see any resonance effects?

**2.3** What happens if you increase the drone mass or gimbal friction? 

**2.4** How do air resistance affect the drone motion? How about disturbances (carefully poke the drone, but stay away from the blades).


## 3. PID Control

**3.1** Damping 
- Reconnect the drone to BetaFlight by plugging back the USB-C cable. 

- Increase the **Damping** setting to the maximum. 

- Disconnect the cable and restart the drone. Apply an input in a direction of your choice like you did in **1.1** 

- Why did you choose this direction?

- Does it oscillate more or less than before?

**3.2** Do the same for tracking.

**3.3** How does **PID tuning changes responsiveness** and affects (reduces or increases) unwanted oscillations?

<!--- ## Guided Exploration --->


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