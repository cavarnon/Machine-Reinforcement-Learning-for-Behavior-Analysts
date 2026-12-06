# An Introduction to Machine Reinforcement Learning for Behavior Analysts

This repository accompanies the paper *An Introduction to Machine Reinforcement Learning for Behavior Analysts* and contains seven simulations implemented in Python notebooks. A preprint of the paper is available at [PsyArXiv](https://www.psyarxiv.org/preprint/4m9hw/v1). The simulations are discussed in the paper and illustrate how machine reinforcement learning, particularly Q-learning and its extensions, can model behavioral phenomena familiar to behavior analysts. These materials are intended to support learning, teaching, further research, and reproducibility. All simulations are available in the [simulations folder](<Simulations/>). High-resolution versions of all the figures are available in the [figures folder](<Figures/>).


## Behavior Allocation and Stimulus Control
The first simulation introduces action values, learning rates, and exploration through a simple bandit problem that models a pigeon pecking two keys in an operant chamber. Simple bandits update the value of each action using the following equation: $$Q_{t+1}=Q_t+\alpha(R_{t+1}-Q_t)$$
where $Q$ is the action value, $R$ is the obtained reward, and $\alpha$ is the learning rate. Like the Rescorla-Wagner model of classical conditioning learning occurs when there is a discrepancy between expected and observed outcomes. Actions are selected using an ε-greedy policy, which typically selects the highest-valued action but selects randomly with a proablity of ε. The second simulation extends this to a contextual bandit by introducing antecedent stimuli, illustrating stimulus control. Action values are now specific to each state-action combination:
$$Q(s,a)_{t+1}=Q(s,a)t+\alpha(R{t+1}-Q(s,a)_t)$$

The accompanying paper walks readers through the learning mechanisms introduced in these simulations.
- [Simulation 1 - Behavior Allocation in a Bandit Problem](<Simulations/Simulation 1 - Behavior Allocation in a Bandit Problem.ipynb>)
- [Simulation 2 - Stimulus Control in a Contextual Bandit](<Simulations/Simulation 2 - Stimulus Control in a Contextual Bandit.ipynb>)


## Behavior Chains and Discounted Rewards
The third simulation models a rat in a T-maze and moves from a contextual bandit to full Q-learning by introducing transitions between states, state values, and discounted future rewards. This simulation illustrates choice, behavior chains, conditioned reinforcement, and discounting. A supplementary T-maze simulation extends Q-learning with eligibility traces to model the effects of delayed reinforcement.
- [Simulation 3 - Chains and Discounted Reward](<Simulations/Simulation 3 - Chains and Discounted Reward.ipynb>)
- [Simulation 6 - Eligibility Traces and Delayed Reinforcement](<Simulations/Simulation 6 - Eligibility Traces and Delayed Reinforcement.ipynb>)


The third simulation models a rat in a T-maze and moves from a contextual bandit to full Q-learning by introducing transitions between states, state values, and discounted future rewards. In Q-learning, the value of a state is given by its highest action value:

$$
V(s)=\max_a Q(s,a)
$$

Incorporating discounted future rewards into the learning rule produces the full Q-learning update:

$$
Q(s,a){t+1}=Q(s,a)t+\alpha\left(R{t+1}+\gamma V(s{t+1})-Q(s,a)_t\right)
$$

where $\gamma$ is the discount factor, which determines how strongly future rewards contribute to current action values. This simulation illustrates choice, behavior chains, conditioned reinforcement, and discounting. A supplementary T-maze simulation extends Q-learning with eligibility traces to model the effects of delayed reinforcement.

## Matching in Concurrent VI Schedules
This simulation, inspired by Herrnstein's (1961) classic experiment, illustrates how matching under concurrent variable-interval (VI) schedules can emerge from a molecular learning process. The figure below shows the results of the simulation. Panel A shows a cumulative record from the final session under a concurrent VI 18 – VI 90 schedule. Solid and dashed lines show cumulative left- and right-key pecks, respectively. Diagonal ticks indicate reinforcer delivery. Panel B shows the proportion of left responses as a function of the proportion of left reinforcers for each concurrent-schedule condition, pooled over the final simulated sessions. The diagonal indicates perfect matching.
- [Simulation 4 - Matching in Concurrent VI Schedules](<Simulations/Simulation 4 - Matching in Concurrent VI Schedules.ipynb>)
<img src="Figures/Figure07.png" width="700" alt="Matching in Concurrent VI Schedules">

## Aversive Conditioning in a Shuttle Box
This simulation models a two-compartment shuttle box preparation analogous to those of Seligman and Maier (1967) and Solomon and Wynne (1953) and demonstrates how Q-learning can also model aversive conditioning. The figure below shows the mean latency to cross sides following light onset. Panel A shows one group of agents that received a baseline phase, an escape/avoidance phase in which shock was delivered during a designated shock period unless the agent had changed sides following light onset, and a return to baseline. Panel B shows a second group of agents that received a baseline phase, an escape/avoidance phase, a non-contingent shock phase, and a return to baseline. In both panels, the horizontal line indicates the latency at which shock onset occurred during escape/avoidance.
- [Simulation 5 - Aversive Conditioning in a Shuttle Box](<Simulations/Simulation 5 - Aversive Conditioning in a Shuttle Box.ipynb>)
<img src="Figures/Figure08.png" width="700" alt="Aversive Conditioning in a Shuttle Box">

## Function Approximation and Generalization
This simulation models stimulus generalization using a procedure similar to those used by Guttman and Kalish (1956) and Hanson (1959), in which pigeon agents are trained to peck in the presence of a light of a particular wavelength and then tested across a range of wavelengths. The simulation introduces a simple form of function approximation, which allows action values to generalize across similar stimuli, and compares the ε-greedy policy used in the other simulations to a softmax policy. The figure below shows the results of the simulation. Panel A shows the average peck action values as a function of stimulus wavelength for both policies during the testing phase. Panel B shows the probability of pecking as a function of stimulus wavelength for both policies during the testing phase. In both panels, the vertical dotted lines indicate the training stimulus.
- [Simulation 7 - Function Approximation and Generalization](<Simulations/Simulation 7 - Function Approximation and Generalization.ipynb>)
<img src="Figures/FigureS3.png" width="700" alt="Function Approximation and Generalization">


## License

The materials in this repository are made available under the [MIT License](LICENSE).

## Intended Use

These materials are shared to support human learning, teaching, scientific research, and reproducibility. The authors expressly request that these materials not be collected, incorporated into training datasets, or otherwise used to train generative AI systems.
