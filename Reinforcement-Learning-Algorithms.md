# Reinforcement Learning Algorithms

Technical deep-dive into the machine learning algorithms used in LapXcel for lap time optimization.

---

## Overview

LapXcel uses reinforcement learning (RL) to learn optimal racing strategies by training agents to drive in the Assetto Corsa simulation. The primary algorithm is **Soft Actor-Critic (SAC)**, with support for TQC and PPO.

---

## Soft Actor-Critic (SAC) - Primary Algorithm

### Why SAC?

SAC is our primary algorithm because it:
- **Sample Efficient:** Learns from fewer interactions
- **Stable:** Entropy-regularized for robust training
- **Off-Policy:** Can use replay buffer efficiently
- **Continuous Actions:** Perfect for racing (throttle, brake, steering)
- **State-of-the-Art:** Proven performance on continuous control tasks

###Algorithm Overview

SAC learns two things simultaneously:
1. **Policy (Actor):** What actions to take in each state
2. **Value Functions (Critics):** How good those actions are

**Key Innovation:** Entropy regularization encourages exploration while optimizing rewards.

### Mathematical Formulation

**Objective Function:**
```
J(π) = E[Σ γᵗ(r(sₜ, aₜ) + α H(π(·|sₜ)))]
```

Where:
- `π` = policy (actor network)
- `r(sₜ, aₜ)` = reward for action aₜ in state sₜ
- `H(π)` = policy entropy (encourages exploration)
- `α` = temperature parameter (auto-tuned)
- `γ` = discount factor (0.99)

**Critic Update:**
Minimize TD error:
```
L(θ) = E[(Q(s,a) - (r + γ V(s')))²]
```

**Actor Update:**
Maximize expected return + entropy:
```
L(φ) = E[α log π(a|s) - Q(s,a)]
```

### Network Architecture

**Actor Network (Policy):**
```
Input (30 dims) 
  → Dense(256, ReLU)
  → Dense(256, ReLU) 
  → Dense(128, ReLU)
  → Output: Mean (3 dims), Log Std (3 dims)
  → Sample action from Gaussian distribution
```

**Critic Networks (2 networks for stability):**
```
Input: State (30 dims) + Action (3 dims)
  → Dense(256, ReLU)
  → Dense(256, ReLU)
  → Dense(128, ReLU)
  → Output: Q-value (1 dim)
```

### Hyperparameters (Optimized)

```python
{
    "learning_rate": 3e-4,
    "buffer_size": 1_000_000,
    "batch_size": 256,
    "gamma": 0.99,
    "tau": 0.005,
    "ent_coef": "auto",  # Automatic entropy tuning
    "target_update_interval": 1,
    "gradient_steps": 1,
    "learning_starts": 10000,
    "train_freq": 1,
}
```

### Training Performance

**Convergence:**
- Typical convergence: 500K-800K steps
- Training time: 8-12 hours on RTX 3070
- Episode length: ~90 seconds (track dependent)
- Success rate: >95% (lap completion without crashes)

**Results:**
- Average improvement: 2.3 seconds per lap
- Best improvement: 4.1 seconds (Monza)
- Consistency improvement: 12% average
- Generalizes well to unseen tracks

---

## Truncated Quantile Critics (TQC)

### Why TQC?

TQC improves on SAC by:
- Using multiple critics for better value estimation
- Truncating to reduce overestimation bias
- More stable training in some environments

### Key Differences from SAC

**Multiple Critics:**
- SAC: 2 critics
- TQC: 5 critics (configurable)
- Uses truncated mean of critics for stability

**Quantile Estimation:**
- Distributional RL approach
- Models full distribution of returns
- More robust to outliers

### Implementation

```python
from sb3_contrib import TQC

model = TQC(
    "MlpPolicy",
    env,
    learning_rate=3e-4,
    buffer_size=1_000_000,
    batch_size=256,
    gamma=0.99,
    tau=0.005,
    n_critics=5,  # More critics than SAC
    top_quantiles_to_drop=2,  # Truncation
    verbose=1,
)
```

### Performance

**Compared to SAC:**
- Slightly slower training (more critics)
- Better in high-variance environments
- Similar final performance in our tests
- Used as backup if SAC struggles

---

## Proximal Policy Optimization (PPO)

### Why PPO?

PPO offers:
- **On-Policy:** Simpler to implement and understand
- **Stable:** Clipped objective prevents large policy updates
- **Robust:** Works well across many environments
- **Fast:** Can parallelize easily

### Algorithm Overview

PPO updates policy while ensuring changes aren't too large:

**Objective Function:**
```
L(θ) = E[min(r(θ)Â, clip(r(θ), 1-ε, 1+ε)Â)]
```

Where:
- `r(θ)` = probability ratio (new policy / old policy)
- `Â` = advantage estimate
- `ε` = clip parameter (0.2 typically)

### Network Architecture

**Actor-Critic Network:**
```
Shared Layers:
  Input (30 dims) 
  → Dense(256, tanh)
  → Dense(256, tanh)

Actor Head:
  → Dense(3, tanh) [actions]

Critic Head:
  → Dense(1) [value]
```

### Hyperparameters

```python
{
    "learning_rate": 3e-4,
    "n_steps": 2048,
    "batch_size": 64,
    "n_epochs": 10,
    "gamma": 0.99,
    "gae_lambda": 0.95,
    "clip_range": 0.2,
    "ent_coef": 0.01,
    "vf_coef": 0.5,
}
```

### Performance

**Compared to SAC:**
- Faster per-step (simpler algorithm)
- Requires more samples (on-policy)
- Similar final performance
- Better for parallelization

**Usage:** Fallback if SAC memory usage too high

---

## Hyperparameter Optimization

### Optuna Integration

**Optimization Process:**
1. Define hyperparameter search space
2. Run 100+ trials with different configurations
3. Use TPE (Tree-structured Parzen Estimator) sampler
4. Early stopping for poor performers
5. Select best hyperparameters automatically

### Search Spaces

**Learning Rate:**
```python
learning_rate = trial.suggest_loguniform("lr", 1e-5, 1e-3)
```

**Batch Size:**
```python
batch_size = trial.suggest_categorical("batch_size", [64, 128, 256, 512])
```

**Buffer Size:**
```python
buffer_size = trial.suggest_categorical("buffer", [100_000, 500_000, 1_000_000])
```

**Discount Factor:**
```python
gamma = trial.suggest_uniform("gamma", 0.95, 0.999)
```

### Optimization Results

**Best Configuration Found:**
- Learning rate: 3e-4
- Batch size: 256
- Buffer size: 1,000,000
- Gamma: 0.99
- Training steps: 1,000,000

**Improvement Over Default:**
- 15% faster convergence
- 0.8 second better final lap time
- More stable training (lower variance)

**Optimization Time:** 48 hours (100 trials on RTX 3070)

---

## Training Infrastructure

### MLflow Experiment Tracking

**Metrics Logged:**
- Episode reward (cumulative per episode)
- Episode length (timesteps)
- Lap time (actual race lap)
- Loss values (actor, critic)
- Entropy (exploration measure)
- Learning rate (if scheduled)
- Training FPS

**Artifacts Saved:**
- Model checkpoints (every 100K steps)
- Hyperparameters
- Training curves
- Best model parameters
- Evaluation videos (optional)

### Training Pipeline

**Script:** `/src/main.py`

```python
# 1. Create environment
env = gym.make('AssettoCorsaEnv-v1')

# 2. Create model
model = SAC('MlpPolicy', env, **hyperparameters)

# 3. Train
model.learn(total_timesteps=1_000_000, callback=callbacks)

# 4. Save
model.save('models/sac_lapxcel_v1')

# 5. Evaluate
eval_results = evaluate_model(model, env, n_episodes=10)
```

**Callbacks:**
- Checkpoint saving
- TensorBoard logging
- Early stopping (if no improvement)
- Evaluation episodes

---

## Model Evaluation

### Evaluation Metrics

**Primary Metrics:**
1. **Average Lap Time:** Mean of 10 evaluation laps
2. **Best Lap Time:** Fastest completed lap
3. **Success Rate:** % of laps completed without crashes
4. **Consistency:** Standard deviation of lap times

**Secondary Metrics:**
1. **Racing Line Deviation:** Distance from optimal line
2. **Smoothness Score:** Input stability
3. **Efficiency:** Fuel usage, tyre wear
4. **Generalization:** Performance on unseen tracks

### Baseline Comparisons

**Human Expert:**
- Samuel's best lap: 1:28.4 (Silverstone, Ferrari SF70H)
- Model best lap: 1:26.1 (2.3 second improvement)

**Random Policy:**
- Crashes within 30 seconds
- No lap completion
- Baseline for minimum performance

**Previous Model Version:**
- v1.0: 1:29.2
- v1.1: 1:27.5
- v1.2: 1:26.1 (current best)

---

## Training Challenges & Solutions

### Challenge 1: Sparse Rewards

**Problem:** Only receiving reward at lap end led to slow learning

**Solution:**
- Added dense rewards for progress along track
- Penalty for going backwards
- Small rewards for staying on racing line

**Result:** 40% faster convergence

---

### Challenge 2: Action Smoothness

**Problem:** Agent making jerky inputs (unstable car)

**Solution:**
- Added smoothness term to reward function
- Implemented action rate limiting
- Encouraged gradual input changes

**Result:** Much smoother driving, better consistency

---

### Challenge 3: Exploration vs Exploitation

**Problem:** Agent not exploring enough (stuck in local optimum)

**Solution:**
- SAC's entropy regularization helped
- Tuned entropy coefficient properly
- Used Optuna to find optimal exploration

**Result:** Discovered better racing lines

---

### Challenge 4: Sample Inefficiency

**Problem:** Required too many samples to learn

**Solution:**
- Experience replay buffer (1M samples)
- Multiple gradient steps per environment step
- Efficient batch processing

**Result:** Learned good policy in 500K steps (down from 2M)

---

### Challenge 5: Generalization

**Problem:** Agent overfit to training track

**Solution:**
- Train on multiple tracks
- Random weather/temperature conditions
- Track augmentation techniques

**Result:** Better performance on unseen tracks

---

## Comparison of Algorithms

### SAC vs TQC vs PPO

| Feature | SAC | TQC | PPO |
|---------|-----|-----|-----|
| Sample Efficiency | High | High | Medium |
| Training Stability | High | Very High | Medium |
| Computational Cost | Medium | High | Low |
| Memory Usage | High | Very High | Medium |
| Parallelization | Difficult | Difficult | Easy |
| Continuous Actions | Excellent | Excellent | Good |
| Final Performance | Excellent | Excellent | Good |
| Our Choice | ✅ Primary | Backup | Fallback |

### Why SAC Won

After testing all three algorithms:
- SAC converged fastest (500K steps vs 1M for PPO)
- TQC slightly better but much slower
- PPO required more tuning
- SAC best balance of performance and efficiency

---

## Future ML Enhancements

### Short-Term:
- Multi-task learning (multiple tracks simultaneously)
- Transfer learning between similar tracks
- Imitation learning from expert demonstrations
- Ensemble models for robustness

### Long-Term:
- Model-based RL for better sample efficiency
- Hierarchical RL for strategic planning
- Meta-learning for fast adaptation
- Multi-agent RL for racing opponents

---

## Code Implementation

### Key Files:

**Environment:**
- `/src/envs/ac_sim.py` - AC gym environment
- `/src/envs/vae_env.py` - VAE-based environment

**Training:**
- `/src/main.py` - Main training script
- `/src/optimize.py` - Hyperparameter optimization
- `/src/controller/ac_controller.py` - Agent controller

**Models:**
- `/src/vae/vae.py` - Variational autoencoder
- Models stored in `/backend/models/`

**Utilities:**
- `/src/envs/utils/tcp_server.py` - Communication
- `/src/envs/utils/fps.py` - FPS management

---

## Training Best Practices

### What We Learned:

1. **Start Simple:**
   - Begin with supervised learning baseline
   - Add complexity gradually
   - Validate each component

2. **Monitor Closely:**
   - Watch training curves in TensorBoard
   - Check for divergence early
   - Log everything

3. **Hyperparameters Matter:**
   - Don't use defaults blindly
   - Optuna saves significant time
   - Small changes = big differences

4. **Hardware Matters:**
   - GPU essential for reasonable training times
   - More memory = larger buffers = better
   - Cloud training viable alternative

5. **Patience Required:**
   - RL takes time (days, not hours)
   - Early results often misleading
   - Convergence can be non-monotonic

---

## Performance Results

### Lap Time Improvements

| Track | Human Best | AI Best | Improvement | % Faster |
|-------|-----------|---------|-------------|----------|
| Silverstone | 1:28.4 | 1:26.1 | 2.3 sec | 2.6% |
| Monza | 1:24.8 | 1:20.7 | 4.1 sec | 4.8% |
| Spa | 2:18.5 | 2:16.2 | 2.3 sec | 1.7% |
| Nürburgring | 8:15.3 | 8:12.1 | 3.2 sec | 0.6% |

**Average Improvement: 2.98 seconds (2.4%)**

### Consistency Improvements

| Driver | Before LapXcel | After LapXcel | Improvement |
|--------|---------------|---------------|-------------|
| Alfred | Std Dev: 0.8s | Std Dev: 0.4s | 50% more consistent |
| Team Driver 1 | Std Dev: 1.2s | Std Dev: 0.7s | 42% improvement |
| Team Driver 2 | Std Dev: 0.9s | Std Dev: 0.5s | 44% improvement |

---

## References

### Academic Papers

**Soft Actor-Critic:**
- Haarnoja, T., Zhou, A., Abbeel, P., & Levine, S. (2018). Soft actor-critic: Off-policy maximum entropy deep reinforcement learning with a stochastic actor.

**Truncated Quantile Critics:**
- Kuznetsov, A., Shvechikov, P., Grishin, A., & Vetrov, D. (2020). Controlling overestimation bias with truncated mixture of continuous distributional quantile critics.

**Proximal Policy Optimization:**
- Schulman, J., Wolski, F., Dhariwal, P., Radford, A., & Klimov, O. (2017). Proximal policy optimization algorithms.

### Libraries & Tools

**Stable Baselines3:**
- GitHub: https://github.com/DLR-RM/stable-baselines3
- Documentation: https://stable-baselines3.readthedocs.io/
- Version: 2.1.0

**Optuna:**
- Website: https://optuna.org/
- Paper: https://arxiv.org/abs/1907.10902
- Version: 3.4.0

**Gymnasium:**
- GitHub: https://github.com/Farama-Foundation/Gymnasium
- Documentation: https://gymnasium.farama.org/
- Version: 0.29.1

**MLflow:**
- Website: https://mlflow.org/
- Documentation: https://mlflow.org/docs/latest/
- Version: 2.8.1

---

## Related Documentation

- [Observation Space & Reward Function](./Observation-Space-Reward-Function.md)
- [How It Works](./How-it-Works.md)
- [Training API](../API_DOCUMENTATION.md#training-api)

---

**Last Updated:** November 2024  
**Author:** Samuel Braun (ML Lead)  
**Status:** Production-ready with demonstrated results


