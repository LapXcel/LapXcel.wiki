Our observation space will be focused on 4 parameters, speed, world_loc_x, world_loc_y, world_loc_z, velocity_x and velocity_y.

Observations is a Box with the following data:
- "speed_kmh": The speed of the car in km/h [0.0, max_speed]
- "world_loc_x": The world's x location of the car [-2000.0, 2000.0]
- "world_loc_y": The world's y location of the car [-2000.0, 2000.0]
- "world_loc_z": The world's z location of the car [-2000.0, 2000.0]
- "velocity_x": The x velocity of the car [-max_speed, max_speed]
- "velocity_z": The z velocity of the car [-max_speed, max_speed]