# Mars Rover Decision-Making Under Uncertainty

## Team composition and task split
| Member | ML ownership | Supporting area |
|---|---|---|
| Rosa | **Cost-aware decision-making:** energy/travel cost model, cost-aware UCB (value per unit energy). *Stretch:* RL to learn how exploratory to be as the battery drains. | Data prep: terrain and CRISM grids, science map |
| Jair | **Bayesian optimisation strategies:** UCB acquisition, the exploration–exploitation setting (beta), plus random and greedy baselines. | Experiment runner: batch missions, metrics, statistics, results plots |
| Siyu | **GP model (the rover's belief):** kernel choice, hyperparameter fitting, noise level, checking uncertainty is sensible. *Stretch:* transfer learning, reusing GP settings learned at Gale crater on Jezero.  | Website: live visualisation of path, GP mean, uncertainty and decisions |

## Project idea
An autonomous rover explores a real region of Jezero crater, Mars (Perseverance's landing site)
and must decide **where to sample next** with a **limited energy budget** and **uncertain scientific value**.

- **Environment:** a ~11 x 9 km grid built from public NASA data: HiRISE terrain (slope = travel cost and hazards)
  and CRISM mineral maps (carbonates/clays = hidden "science value").
- **Decision-making:** a Gaussian Process models the rover's belief about the terrain; Bayesian optimisation chooses
  the next sample site. We compare random, greedy, standard BO (UCB) and **cost-aware BO** (value per unit energy).
- **Hypothesis:** accounting for travel cost lets the rover collect more science before its battery runs out.
- **Output:** an interactive website showing the rover's path, beliefs, uncertainty and decisions live,
  plus a statistical comparison over many simulated missions.
- **Stretch goals:** transfer learning between Mars sites; a learned (RL) exploration schedule.



## Grant support request
| Item | Purpose | Estimated cost |
|---|---|---|
| Claude Team monthly plan | AI coding assistance for rapid prototyping of simulator, agents and interface | ~£18 |

All data used is free and public (NASA PDS / USGS). Compute uses the provided workstation.