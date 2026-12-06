---
ai_involvement: human-written
---

# Course Outline

## Module 1: Introduction: Introducing RL
- 1.1 Introduction to Reinforcement Learning (RL); Examples; Elements of Reinforcement Learning (Policy, Reward, Value, Model of the environment) & their characteristics; Example: RL for Tic-Tac-Toe; Historical Background
- 1.2 Multi-armed Bandit Problem - Motivation and Problem Statement; Incremental solution to the stationary & non-stationary MAB problems; Exploration vs. Exploitation tradeoff; Bandit Gradient Algorithm as Stochastic Gradient Ascent; Associative Search

## Module 2: MDP: Framework
- 2.1 (Finite) Markov Decision Processes: Modelling Agent-Environment interaction using MDP; Examples; Discussion on Goals
- 2.2 Rewards & Returns; Policy and Value Functions
- 2.3 Bellman Equation for value functions
- 2.4 Optimal Policy and Optimal Value functions

## Module 3: Approaches to Solving Reinforcement Problems
- 3.1 Dynamic Programming Solution (Policy Iteration; Value Iteration; Generalized policy iteration; Efficiency of Dynamic Programming)
- 3.2 Monte Carlo (MC) Methods (MC prediction, MC control, incremental MC)
- 3.3 Temporal-Difference (TD) Learning
- 3.4 Discussion on Other Classic Approaches that combine 3.1, 3.2, 3.3

## Module 4: Discuss the classification of DRL Approaches, Algorithms, and Applications
- 4.1 Model-Based vs. Model Free
- 4.2 Value-based vs. Policy-Based
- 4.3 On-Policy vs. Off-Policy
- 4.4 Deep Learning as a Function Approximator and Review of Related Literature

## Module 5: Value-Based DRL Methods
- 5.1 Function approximation; Feature Construction for Linear Methods (Tile Coding, Asymmetric Tile Coding)
- 5.2 Linear function approximation; Semi-Gradient TD methods; Off-policy function approximation TD divergence
- 5.3 Deep Q Network; Double DQN; Duelling networks, Prioritized Replay, Rainbow

## Module 6: Policy Gradients Methods
- 6.1 Policy Gradient Methods, Policy Gradient Theorem
- 6.2 REINFORCE algorithm, REINFORCE with baseline algorithm
- 6.3 Actor-Critic methods (A2C, A3C), REINFORCE algorithm for continuing problems (problems without episode boundaries)
- 6.4 Proximal Policy Optimization
- 6.5 Entropy regularization
- 6.6 Continuous Control Algorithms - Deterministic Policy Gradient, Soft SAC, DDPG, TD3

## Module 7: Model-Based Deep RL
- 7.1 Upper-Confidence-Bound Action Selection
- 7.2 Monte-Carlo tree search
- 7.3 AlphaGo Zero, MuZero, PlaNet

## Module 8: Imitation Learning
- 8.1 Introduction to Imitation Learning
- 8.2 Imitation Learning Via Supervised Learning, Behavior Cloning, Inverse Reinforcement Learning
- 8.3 GAIL; Dataset augmentation, DAGGER
- 8.4 Applications in autonomous Driving, Game Playing, and Robotics

# Exam Syllabus

## Mid semester exam - closed book
Modules 1 to 4

## Comprehensive exam - open book
Modules 1 to 8
