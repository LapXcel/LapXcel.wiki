# **Project Summary by End of Term 1**

### **Contributions by Team Members and Estimated Time Spent by Each Team Member**

The project was divided equally across all four team members, despite the commit imbalance, due to the nature of the work being more research-intensive and fine-tuning-focused. Each member contributed to different aspects of the project, from initial research and setting up the environment to implementing algorithms and model fine-tuning.

| Team Member          | Contribution Description                                                                 | Time Spent (Hours) |
|----------------------|--------------------------------------------------------------------------------------------|--------------------|
| [Colby Todd](https://www.linkedin.com/in/colbytodd/) | Responsible for committing code related to the reinforcement learning environment setup, reward functions, data handling, and integration of various modules. | 36                 |
| [Engy Elsayed](https://www.linkedin.com/in/engy-els) | Focused on the research, algorithm development, model training, and evaluation, playing a key role in model fine-tuning and optimization strategies. | 36                 |
| [Sarah Siage](https://www.linkedin.com/in/sarah-siage-167144224) | Conducted research on integrating the simulation with Assetto Corsa, data collection methods, and pre-processing for model training. | 35                 |
| [Samuel Braun](https://www.linkedin.com/in/samuel-braun-5a1435221/) | Handled system architecture, reinforcement learning algorithms, and commits related to the overall setup and integration of the project. Contributed to the overall optimization and research process. | 33              

---

### **Summary of Issues Considered and Resolved**

Throughout the project, several key issues were encountered and resolved:

- **Reward Function**: One of the most significant challenges was defining the reward function to properly guide the agent. It had to be carefully designed to ensure that the agent received appropriate feedback for each action, promoting optimal lap times and efficient driving. We used reward shaping to improve convergence speed and prevent the model from getting stuck in local minima.
  
- **Lack of Funding**: With limited financial resources, we had to rely on more affordable cloud computing solutions, and we experienced constraints in running large-scale experiments. This limited the number of computational resources we could allocate for training the models.

- **Computational Power Limitations**: The strength of the available computational engines was a concern throughout the project. Running reinforcement learning models, particularly for a real-time simulation, requires significant computational resources, and the cost of high-end instances (e.g., GPU-based) limited the scope of our experiments. We only worked with **Sam's local 4080 GPU**, which was cost-effective but not nearly as powerful as other options.

---

### **Have You Achieved What You Planned for the First Semester?**

Yes, we have far exceeded the goals set for the first semester. Initially, we aimed to set up the reinforcement learning environment and create a basic model for lap time optimization. However, we now have a fully functioning model with most of the core components in place, including working observation spaces, reward functions, and a successfully trained reinforcement learning agent. The model just requires fine-tuning to perfect its performance and handle additional tracks and car types.

---

### **Plan for the Second Semester**

For the second semester, we plan to complete the **fine-tuning** of the model to ensure it performs optimally across various racing tracks and cars. This will involve additional **training iterations** and improving the reward function to further refine agent decision-making. Additionally, we will focus on **developing a user-friendly dashboard**, allowing users to interact with the system, visualize performance, and receive insights in an intuitive way. This dashboard will provide a seamless experience for sim racers to access telemetry data, performance suggestions, and lap time predictions.
