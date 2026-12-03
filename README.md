# An Introduction to Machine Reinforcement Learning for Behavior Analysts

This repository accompanies the paper *An Introduction to Machine Reinforcement Learning for Behavior Analysts* and contains seven simulations implemented in Python as Jupyter notebooks. The simulations illustrate how machine reinforcement learning (MRL), particularly Q-learning and its extensions, can model behavioral phenomena familiar to behavior analysts. Simulations 1–5 are presented in the paper, and Simulations 6–7 provide supplementary demonstrations. These materials are intended to support learning, teaching, further research, and reproducibility. If you use these materials, please cite the associated paper: [Paper citation and DOI]. An archived version of this repository is available through Zenodo: [Zenodo concept DOI].

## Simulations

<!-- Replace the illustrative figure filenames and folder paths below with the exact names of the high-resolution files in the repository. -->

### Simulation 1: Behavior Allocation in a Bandit Problem

A pigeon agent chooses between two keys that deliver food with different probabilities. This simulation introduces action values, learning rates, and the exploration–exploitation problem, showing how behavior changes through experience with its consequences.

[View Jupyter notebook](Simulation%201%20-%20Behavior%20Allocation%20in%20a%20Bandit%20Problem.ipynb)

![Figure 1](Figures/Figure%201.png)

### Simulation 2: Stimulus Control in a Contextual Bandit

A tone signals which of two keys is more likely to produce food. This simulation introduces state-dependent action values and demonstrates how differential reinforcement can establish stimulus control over responding.

[View Jupyter notebook](Simulation%202%20-%20Stimulus%20Control%20in%20a%20Contextual%20Bandit.ipynb)

![Figure 2](Figures/Figure%202.png)

### Simulation 3: Chains and Discounted Reward

A rat agent learns to navigate a T-maze to obtain food. This simulation demonstrates how Q-learning assigns value to actions that lead to later rewards, how discounting affects the efficiency of behavior chains, and how it influences choice between smaller, sooner and larger, later rewards.

[View Jupyter notebook](Simulation%203%20-%20Chains%20and%20Discounted%20Reward.ipynb)

![Figure 3](Figures/Figure%203.png)

![Figure 4](Figures/Figure%204.png)

![Figure 5](Figures/Figure%205.png)

![Figure 6](Figures/Figure%206.png)

### Simulation 4: Matching in Concurrent VI Schedules

A pigeon agent responds under concurrent variable-interval (VI) schedules based on those used by Herrnstein (1961). This simulation illustrates how patterns of response allocation resembling the matching law can emerge from learning at the level of individual responses.

[View Jupyter notebook](Simulation%204%20-%20Matching%20in%20Concurrent%20VI%20Schedules.ipynb)

![Figure 7](Figures/Figure%207.png)

![Supplementary cumulative records](Figures/Supplemental%20Cumulative%20Records.png)

![Supplementary action-value plots](Figures/Supplemental%20Action%20Value%20Plots.png)

### Simulation 5: Aversive Conditioning in a Shuttle Box

Agents learn to cross a shuttle box to escape or avoid simulated shock. This simulation illustrates the acquisition and persistence of avoidance behavior and explores how exposure to non-contingent shock can affect subsequent extinction.

[View Jupyter notebook](Simulation%205%20-%20Aversive%20Conditioning%20in%20a%20Shuttle%20Box.ipynb)

![Figure 8](Figures/Figure%208.png)

### Simulation 6: Eligibility Traces and Delayed Reinforcement

This supplementary simulation extends the T-maze task from Simulation 3 by introducing eligibility traces, which allow consequences to affect the values of earlier actions. Different trace decay values illustrate how this mechanism affects the propagation of reward value and the acquisition of efficient behavior chains.

[View Jupyter notebook](Simulation%206%20-%20Eligibility%20Traces%20and%20Delayed%20Reinforcement.ipynb)

![Figure S1](Figures/Figure%20S1.png)

![Figure S2](Figures/Figure%20S2.png)

### Simulation 7: Function Approximation and Generalization

This supplementary simulation models stimulus generalization in a pigeon agent trained to peck in the presence of a particular wavelength of light. It uses function approximation to estimate action values for novel stimuli and compares how ε-greedy and softmax policies translate these values into responding.

[View Jupyter notebook](Simulation%207%20-%20Function%20Approximation%20and%20Generalization.ipynb)

![Figure S3](Figures/Figure%20S3.png)

## License

The materials in this repository are made available under the [MIT License](LICENSE).

## Intended Use

These materials are shared to support human learning, teaching, scientific research, and reproducibility. The authors expressly request that these materials not be collected, incorporated into training datasets, or otherwise used to train generative AI systems.
