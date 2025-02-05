# 2025-01-29
 - I want to be able to improve with at least one car on one track
 - I want to calculate the best possible lap time
 - I want this to be based off of telemetry data
 - I want insights on how to improve my driving
 - I want my data stored securely
 - I want it to not be super slow
 - I want an nice UI
 - I want to be able to access it on the web
 - It should be reliable
 - My data should be processed properly
# 2025-01-1
 - Client wants to get better at sim racing
 - Wants a tool that will help improve their lap time
# 2025-01-05
- We are going to train on a windows EC2 spot instance (ex: g5.xlarge 0.28 USD/h roughly). Run the game and the training on there
- Model to use is CrossQ
- Initial training will be done on Sam's 4080
- The model will be trained using reinforcement learning
- For the model: give more points for "doing good", such as staying on the trajectory (that we will be manually setting until we find a better way)
- Acceleration, braking and steering will be the main topics to focus on for now
- What we should plan on doing now: set up the gym environment, create interaction between the game and the model, create reward
