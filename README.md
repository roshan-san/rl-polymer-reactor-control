# RL control of a polymer reactor

Research internship at the University of Nottingham Malaysia, July to December 2026.
Supervisors: Dr. Senthil Kumar Arumugasamy (Nottingham Malaysia) and Dr. N. Rajasekhar (NIT Trichy).

**Status:** literature study and controller design are done. Code starts when I get the lab's process model.

## The problem

An enzyme (Candida antarctica lipase B) turns ε-caprolactone into polycaprolactone (PCL), a biodegradable polymer.
The goal is to hold the polymer's molecular weight (Mn) at a setpoint by adjusting the reactor temperature (60–80 °C) and the stirring speed.

The lab's 2015 linear MPC ends 10–13% off the setpoint and overshoots by up to 46%. The lab's 2022 papers name model-based control as the next step. This project tests a reinforcement learning controller (TD3) on the same process.

## What I've done

**Read the lab's work and the RL control papers closest to it**, with notes on each:

- The process model: a hybrid ODE + neural-network model (2014) and the linear MPC built on it (2015)
- ML models of the process (2022, two papers)
- TD3 on an ethanol bioreactor (2024) and multi-agent TD3 on a three-tank system (2023)
- DDPG controlling molecular weight in a polymerization reactor (Ma et al., 2019)

**Mapped where RL has been used in process control:**

| System | Paper | Algorithm | Controlled |
|---|---|---|---|
| Ethanol bioreactor | Rajasekhar 2024 | TD3 vs DDPG | Temperature |
| Three-tank system | Rajasekhar 2023 | Multi-agent TD3 | Tank levels |
| Semi-batch polymerization | Ma 2019 | DDPG | Mw trajectory |
| Batch polymerization | Yoo 2021 | Monte-Carlo DDPG | Polymer quality |
| Polyethylene reactor | Hong 2024 | DDPG + PID cascade | Bed temperature |
| Batch bioprocess | Petsagkourakis 2020 | Policy gradient | Batch recipe |

**Found four gaps that recur in these papers:**

1. One training run, no seeds
2. Small disturbances only (0.5–5%)
3. Weak baselines: only DDPG, or only PI
4. No tests against plant–model mismatch

**Estimated the MPC baseline's error** from the hourly Mn values in the 2015 paper, which reports no error metrics:

| Setpoint (g/mol) | IAE, 0–7 h | Final error | Peak overshoot |
|---|---|---|---|
| 2000 | 4805 | +13.5% | +46% |
| 2500 | 3291 | −10.9% | +17% |
| 3000 | 4728 | −13.4% | never reached |

**Chose TD3:**

- The actions (temperature, stirring speed) are continuous, which rules out DQN.
- The simulator is slow. TD3 is off-policy, so it reuses every sample from a replay buffer, while PPO needs many more episodes.
- In both Rajasekhar papers TD3 beat DDPG, and using it keeps the metrics comparable.

**Designed the environment:**

- State: Mn, the error, the integral of the error, time in the batch
- Action: temperature 60–80 °C, stirring speed (to confirm with the lab)
- Reward: −C·|error|
- Episode: one batch of about 7 hours, a step every 5–10 minutes
- Setpoints: 2000, 2500 and 3000 g/mol

I presented the review and this plan to my supervisors on 25 October 2026.

## Plan

1. Code the reaction ODEs with an Arrhenius rate law, load the lab's neural network for Mn, and wrap both in a Gymnasium environment. Check it against the 2014 experimental data.
2. Train TD3, then compare it with DDPG, SAC, PPO, a tuned PID and the 2015 MPC over 5 seeds, scored by ISE, IAE and control effort.
3. Test each controller with 10% measurement noise, larger disturbances and plant–model mismatch.

Related: [rl-td3-from-scratch](https://github.com/roshan-san/rl-td3-from-scratch), where I write TD3 without RL libraries.
