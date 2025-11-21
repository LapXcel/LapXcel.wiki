# Observation Space & Reward Function

Technical specification of the reinforcement learning environment design for lap time optimization.

---

## Observation Space

The observation space represents the current state of the vehicle and environment that the RL agent observes to make decisions.

### Vehicle State (12 dimensions)

**Speed and Velocity:**
- `speed_kmh`: Current speed in km/h [0, 400]
- `velocity_x`: Lateral velocity component [-200, 200]
- `velocity_y`: Vertical velocity component [-50, 50]
- `velocity_z`: Longitudinal velocity component [-200, 200]

**Driver Inputs:**
- `throttle`: Throttle position [0, 1]
- `brake`: Brake position [0, 1]
- `steering`: Steering angle [-1, 1]
- `gear`: Current gear [0, 8]

**Vehicle Dynamics:**
- `g_force_lateral`: Lateral g-force [-4, 4]
- `g_force_longitudinal`: Longitudinal g-force [-4, 4]
- `slip_angle`: Vehicle slip angle [-45, 45] degrees
- `rpm`: Engine RPM [0, 10000]

### Track Position (6 dimensions)

**Global Position:**
- `position_x`: X coordinate in track space
- `position_y`: Y coordinate in track space
- `position_z`: Z coordinate in track space

**Orientation:**
- `yaw`: Heading angle [0, 360] degrees
- `pitch`: Pitch angle [-45, 45] degrees
- `roll`: Roll angle [-45, 45] degrees

### Track Information (8 dimensions)

**Racing Line:**
- `distance_from_optimal_line`: Distance from ideal racing line [0, 10] meters
- `track_position`: Position across track width [0, 1] (0=left, 1=right)
- `sector`: Current sector [1, 2, 3]

**Track Geometry:**
- `upcoming_corner_angle`: Next corner sharpness [0, 180] degrees
- `upcoming_corner_distance`: Distance to next corner [0, 500] meters
- `track_gradient`: Current track slope [-20, 20] degrees

**Timing:**
- `current_lap_time`: Time since lap start [0, 300] seconds
- `gap_to_theoretical_best`: Gap to best possible lap time [-10, 30] seconds

### Tyre State (4 dimensions)

**Temperatures:**
- `avg_tyre_temp`: Average tyre temperature [0, 150] celsius
- `tyre_temp_variance`: Temperature difference between tyres [0, 50]

**Wear:**
- `avg_tyre_wear`: Average tyre wear [0, 100] percentage
- `tyre_wear_variance`: Wear difference between tyres [0, 50]

### Total Observation Space: 30 dimensions

All values normalized to [-1, 1] or [0, 1] for neural network input.

---

## Action Space

The action space represents the control outputs the RL agent can produce.

### Continuous Actions (3 dimensions)

**Primary Controls:**
- `throttle_action`: Target throttle position [0, 1]
- `brake_action`: Target brake position [0, 1]
- `steering_action`: Target steering angle [-1, 1]

**Implementation:**
- Continuous action space (not discrete)
- Smooth interpolation applied
- Rate limiting on action changes
- Safety constraints enforced

### Action Constraints

**Mutual Exclusivity:**
- Throttle and brake cannot be 100% simultaneously
- Enforced via: `throttle_applied = throttle * (1 - brake * 0.8)`

**Rate Limits:**
- Steering change: max 0.3 per timestep
- Throttle change: max 0.5 per timestep
- Brake change: max 0.8 per timestep (can brake faster than accelerate)

**Safety Constraints:**
- No full throttle + full steering at low speeds
- Automatic stability control in extreme situations
- Prevent actions that would cause car instability

---

## Reward Function

The reward function guides the RL agent toward optimal lap times and driving consistency.

### Primary Reward Components

#### 1. Lap Time Reward (Weight: 0.5)
```python
# Negative reward for time taken (encourage speed)
time_reward = -current_lap_time / target_lap_time

# Bonus for beating previous best
if lap_complete and lap_time < best_lap_time:
    time_reward += 10.0 * (best_lap_time - lap_time)
```

#### 2. Progress Reward (Weight: 0.2)
```python
# Reward for forward progress along track
progress_reward = (distance_traveled - previous_distance) / track_length

# Penalty for going backwards or off track
if distance_delta < 0 or off_track:
    progress_reward = -1.0
```

#### 3. Consistency Reward (Weight: 0.15)
```python
# Reward for staying on racing line
line_reward = -abs(distance_from_optimal_line) / 5.0

# Reward for smooth inputs
smoothness_reward = 0.0
smoothness_reward -= abs(throttle_change) * 0.1
smoothness_reward -= abs(brake_change) * 0.1
smoothness_reward -= abs(steering_change) * 0.2
```

#### 4. Safety Penalties (Weight: 0.15)
```python
# Penalties for mistakes
safety_penalty = 0.0

if collision:
    safety_penalty = -50.0
elif off_track:
    safety_penalty = -5.0
elif cut_corner:
    safety_penalty = -10.0
elif high_slip_angle:
    safety_penalty = -2.0
```

### Combined Reward Formula

```python
total_reward = (
    0.50 * time_reward +
    0.20 * progress_reward +
    0.15 * consistency_reward +
    0.15 * safety_penalty
)

# Normalize to [-1, 1] range
total_reward = np.clip(total_reward, -1.0, 1.0)
```

---

## Reward Shaping

**Progressive Difficulty:**
- Early training: Focus on completing laps without crashes
- Mid training: Optimize racing line and consistency
- Late training: Fine-tune for minimal lap times

**Curriculum Learning:**
1. **Stage 1:** Learn to stay on track
2. **Stage 2:** Learn racing line
3. **Stage 3:** Learn optimal braking points
4. **Stage 4:** Optimize for lap time

---

## Hyperparameters

**SAC Algorithm Hyperparameters:**

| Parameter | Optimal Value | Search Range |
|-----------|---------------|--------------|
| Learning Rate | 3e-4 | [1e-5, 1e-3] |
| Batch Size | 256 | [64, 512] |
| Buffer Size | 1,000,000 | [100k, 2M] |
| Gamma (Discount) | 0.99 | [0.95, 0.999] |
| Tau (Polyak) | 0.005 | [0.001, 0.01] |
| Target Entropy | -3 (auto) | Auto-tuned |
| Training Steps | 1,000,000 | [500k, 2M] |

**Optimization Results:**
- Optuna found optimal hyperparameters in 48 hours
- Best configuration achieved 2.3 second improvement
- Consistent across different tracks
- Stable training with low variance

---

## Environment Details

**Gym Environment:** `AssettoCorsaEnv-v1`

**Episode Termination Conditions:**
- Lap completed successfully
- Off-track for >3 seconds
- Collision with barriers
- Timeout (5 minutes per episode)
- Manual termination

**Reset Behavior:**
- Reset to track start position
- Random starting conditions (temperature, fuel, tyre wear)
- Deterministic seeding for evaluation

**Rendering:**
- Optional visual rendering for debugging
- Real-time metric display
- Track position visualization
- Not used during training (too slow)

---

## Training Performance

**Convergence Metrics:**
- Episode length: Converges to ~90 seconds (track dependent)
- Episode reward: Converges to ~0.85 after 500K steps
- Success rate: >95% lap completion
- Crash rate: <5% of episodes

**Computational Requirements:**
- GPU: NVIDIA RTX 3070 or better
- RAM: 16GB minimum
- Training time: 6-12 hours for 1M steps
- Evaluation: <1ms per action (real-time capable)

---

## Validation & Testing

**Evaluation Protocol:**
1. Train on Track A
2. Evaluate on Track A (seen)
3. Evaluate on Track B (unseen)
4. Compare to human baseline
5. Measure consistency

**Baseline Comparisons:**
- Human expert lap times
- MoTeC optimal lap calculator
- Previous model versions
- Random policy (worst case)

**Success Criteria:**
- Beat human baseline on 70%+ of tracks
- Within 5% of theoretical optimal
- Consistent performance (std dev <2%)
- Safe driving (no crashes)

---

## Challenges & Solutions

**Challenge 1: Reward Function Design**
- **Problem:** Initial reward too sparse (only at lap end)
- **Solution:** Added incremental progress rewards
- **Result:** Much faster convergence

**Challenge 2: Exploration vs Exploitation**
- **Problem:** Agent getting stuck in local optima
- **Solution:** Entropy-based exploration in SAC
- **Result:** Better racing line discovery

**Challenge 3: Sample Efficiency**
- **Problem:** Training required too many samples
- **Solution:** Experience replay + prioritized sampling
- **Result:** 30% faster convergence

**Challenge 4: Generalization**
- **Problem:** Agent overfit to training track
- **Solution:** Multi-track training + data augmentation
- **Result:** Better generalization to new tracks

---

## Future Improvements

**Observation Space:**
- Add opponent vehicle positions (for racing)
- Include weather conditions
- Add track surface type (dry, wet, etc.)
- Include fuel and tyre strategy

**Reward Function:**
- Penalty for tyre overheating
- Reward for fuel efficiency
- Multi-objective optimization
- Adaptive weights based on race strategy

**Algorithms:**
- Test DDPG for comparison
- Explore model-based RL
- Investigate imitation learning
- Ensemble multiple models

---

## References

**Papers:**
- Soft Actor-Critic (Haarnoja et al., 2018)
- Truncated Quantile Critics (Kuznetsov et al., 2020)
- Proximal Policy Optimization (Schulman et al., 2017)

**Libraries:**
- Stable Baselines3: RL algorithms
- Optuna: Hyperparameter optimization
- MLflow: Experiment tracking
- Gym: Environment standard

**Documentation:**
- [Training API Documentation](../API_DOCUMENTATION.md#training-api)
- [ML Pipeline Code](/src/)
- [Reinforcement Learning Algorithms](./Reinforcement-Learning-Algorithms.md)

---

**Last Updated:** November 2024  
**Authors:** Samuel Braun (ML Lead)  
**Status:** Operational and achieving 2-3 second improvements


