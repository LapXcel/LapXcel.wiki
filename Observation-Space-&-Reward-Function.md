# **Observation Space & Reward Function**

### **Observation Space**

In the **Assetto Corsa** environment, the agent (car) operates within a defined observation space that consists of 6 key parameters, which give the agent important information about its current state. These parameters are designed to provide enough data for the agent to make decisions about how to navigate the track.

The observation space is represented as a **Box** in the **Gymnasium** library, which defines the range of each observation.

1. **"speed_kmh"**:  
   - **Description**: The current speed of the car in **km/h**.  
   - **Range**: [0.0, max_speed]  
   - **Purpose**: Helps the agent track its speed, which is crucial for decision-making when it comes to braking and accelerating.

2. **"world_loc_x"**:  
   - **Description**: The x-coordinate of the car's position in the world space.  
   - **Range**: [-2000.0, 2000.0]  
   - **Purpose**: Gives spatial information about the car’s position on the track along the x-axis.

3. **"world_loc_y"**:  
   - **Description**: The y-coordinate of the car's position in the world space.  
   - **Range**: [-2000.0, 2000.0]  
   - **Purpose**: Provides spatial information about the car’s position on the track along the y-axis.

4. **"world_loc_z"**:  
   - **Description**: The z-coordinate of the car's position in the world space, indicating the car's altitude (e.g., if it's off the ground or on the track).  
   - **Range**: [-2000.0, 2000.0]  
   - **Purpose**: Tracks vertical displacement, though less relevant for horizontal movement on the track.

5. **"velocity_x"**:  
   - **Description**: The x-component of the car’s velocity, indicating its horizontal movement along the track.  
   - **Range**: [-max_speed, max_speed]  
   - **Purpose**: Helps the agent understand how fast the car is moving in the x-direction, which is key for knowing when to brake or accelerate.

6. **"velocity_y"**:  
   - **Description**: The y-component of the car’s velocity, showing lateral movement (left and right on the track).  
   - **Range**: [-max_speed, max_speed]  
   - **Purpose**: Tracks lateral movement, crucial for handling corners and maintaining stability on the track.

---

### **Reward Function**

The **reward function** in our environment is designed to guide the agent towards driving strategies that maximize lap times while adhering to race rules and efficiency. The reward structure is crafted to encourage the agent to achieve the following goals:

1. **Lap Time**:
   - **Description**: The faster the lap time, the higher the reward.
   - **Goal**: Encourage the agent to complete laps quickly, optimizing speed while managing stability.

2. **Efficient at Taking Corners**:
   - **Description**: Measure how well the car maintains optimal speed through corners.
   - **Goal**: Reward the agent for smooth cornering, rewarding the agent for maintaining high speeds without losing control or going off-track.

3. **Hitting the Apex**:
   - **Description**: Reward is given if the car’s tires (at least two) touch the curb during a corner, indicating that the apex has been correctly hit.
   - **Goal**: The agent learns to hit the optimal line around corners, where the car should be positioned for the best possible exit speed.

4. **Fuel Consumption**:
   - **Description**: Reward efficient fuel usage per lap.
   - **Goal**: Encourage the agent to drive in a way that conserves fuel, which promotes smooth driving (avoiding unnecessary acceleration and braking).

5. **Throttle & Brake Efficiency**:
   - **Description**: Reward smooth throttle and brake inputs, promoting stability in the car.
   - **Goal**: Ensure the agent’s actions are not jerky but rather smooth and controlled, which leads to more efficient and stable driving.

6. **DRS & ERS Utilization**:
   - **Description**: Reward the optimal usage of **Drag Reduction System (DRS)** and **Energy Recovery System (ERS)**.
   - **Goal**: The agent learns to deploy DRS and ERS at the right times to maximize speed and energy efficiency.

---

### **Penalization Criteria**

Penalties are introduced to discourage the agent from performing undesirable actions that would negatively impact lap time, car health, or track adherence.

1. **Wall Contact**:
   - **Description**: Penalize the agent for any contact with barriers or walls.
   - **Penalty**: The agent receives a heavy penalty for wall collisions, mimicking the real-world consequences of a crash.

2. **Tire Degradation**:
   - **Description**: Penalize the agent for excessive tire wear.
   - **Penalty**: Excessive tire wear leads to decreased performance. The agent is encouraged to drive in a way that conserves tires.

3. **Track Limit Violations**:
   - **Description**: Penalize the agent for exceeding track limits (all four wheels off the track).
   - **Penalty**: There is a significant penalty for violating track limits, encouraging the agent to stay within the track boundaries at all times.

---

### **Reward and Penalty Implementation in Code**

In the code, the reward function is implemented within the `Env` class. Here's a summary of how rewards and penalties are applied:

- **Reward Structure**:
  - The agent receives a reward based on **lap progress**, with a small penalty for each step taken, encouraging the agent to maintain steady progress.
  - **Track progress** is rewarded as the car moves along the track, and **lap completion** is rewarded heavily once the lap is finished.

- **Termination Condition**:
  - The episode terminates when the agent completes a lap (based on `track_progress` and `lap_count`) or when the lap is invalid (e.g., going off-track or crashing).

- **Penalty**:
  - Penalties are applied if the agent makes mistakes, such as hitting walls or exceeding track limits. The reward is heavily penalized in these cases to discourage these behaviors.

---

### **Putting It All Together**

The **reward function** and **observation space** work together to guide the agent toward optimal performance in the Assetto Corsa racing environment. By encouraging fast lap times, smooth driving, efficient fuel and tire usage, and careful management of DRS/ERS, the agent learns to optimize its actions for the best possible lap times while avoiding costly mistakes such as wall collisions and track limit violations.

With this setup, the agent should be able to improve lap times iteratively while gaining insights into driving techniques like braking points, cornering, and throttle modulation.