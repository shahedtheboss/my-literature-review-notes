# Literature overview for the DQN comparison paper (Paper 1)

**Project:** a controlled comparison of DQN, Double DQN (DDQN), Dueling Double DQN (D3QN) and Rainbow DQN, each with and without a decaying scripted guide, for LiDAR-based mapless goal navigation of a TurtleBot3 in ROS 2 Humble / Gazebo. All methods share the same state (52), actions (7), reward, budget (200 episodes), 5 seeds, and a 5-pose evaluation. Multi-seed statistics.

**How this was made (2026-11-16):**
- Titles, authors, venues and summaries were taken from the **first two pages of each PDF** in this folder. Experiment sections were not read.
- Key claims were spot-checked against the PDFs: Yin 2023 (+174 / 65 / 61% success over D3QN), Frontiers 2025 (TurtleBot3 / Gazebo), de Moraes 2023 (TurtleBot3).
- **Venue** gives what the PDF prints. Where the PDF prints none, a *likely venue* from memory is marked **(verify)**. Check it on Google Scholar or DBLP before it goes in the reference list.
- Relevance is judged against **Paper 1**. Paper 2 relevance (the guided ablation) is noted where it differs.

**Tiers:**
- **S:** must read closely and must cite. It defines your contribution or your closest competitor.
- **A:** must cite; skim the method and results.
- **B:** cite once for background.
- **C:** optional; for the related-work paragraph or Paper 2.

---

## Ranking at a glance

| Rank | Tier | Paper | Why it ranks here |
|---|---|---|---|
| 1 | S | Yin et al. 2023, *Mapless Local Path Planning (RND3QN)*, Sensors | Closest prior work: a DQN-family (D3QN variant) on **TurtleBot3 + Gazebo + LiDAR**, against D3QN. Your direct competitor and benchmark |
| 2 | S | de Moraes et al. 2023, *Double DRL for Low-Dimensional Sensing Mapless Navigation* | **DQN vs DDQN** comparison for LiDAR mapless navigation on TurtleBot3. The nearest "algorithm comparison" precedent |
| 3 | S | Hessel et al. 2018, *Rainbow* | Defines your strongest method and its components; the ablation logic you extend |
| 4 | S | Han et al. 2023, *Improved Robot Path Planning (DDQN)*, Sensors | DDQN with an **expert-experience module guiding early ε-greedy exploration**. The closest prior use of a guide in a DQN-family navigation agent |
| 5 | S | Smart & Kaelbling 2002, *Effective RL for Mobile Robots* | Founding idea: supplied control bootstraps RL on robots with sparse rewards. Your professor's reference; the motivation for the guide |
| 6 | S | Agarwal et al. 2021, *Statistical Precipice* | Your statistics: IQM, bootstrap intervals, few-run reporting. Reviewers expect it |
| 7 | S | Fortunato et al. 2018, *NoisyNets* | Explains Rainbow's exploration, and the **action-collapse mechanism** you measured |
| 8 | S | Henderson et al. 2018, *Deep RL that Matters* | Justifies 5 seeds, fixed protocol, reporting variance |
| 9 | A | van Hasselt et al. 2016, *Double DQN* | Defines DDQN and the overestimation claim you test |
| 10 | A | Wang et al. 2016, *Dueling Networks* | Defines the dueling architecture in D3QN |
| 11 | A | Mnih et al. 2013, *Playing Atari with DRL* (DQN) | Defines DQN, your baseline. (Also cite the 2015 *Nature* DQN paper, which isn't in this folder) |
| 12 | A | Alexander et al. 2025, *Adaptive Emergency Response & Crowd Navigation*, Front. Robot. AI | Recent **TurtleBot3 + ROS 2 Gazebo** comparison (DQN vs DDPG vs TD3). Shows the topic is current; a different algorithm family |
| 13 | A | Nagaraj & Rao, *DQN with TurtleBot* (ENPM690 report) | Your professor's reference; same robot and moving cylinders. **Grey literature** (course report): cite carefully, or use it only as motivation |
| 14 | A | Xie et al. 2018, *Learning with Stochastic Guidance for Navigation* | A stochastic switch between the agent and a heuristic controller. Very close to your guide idea (in DDPG) |
| 15 | A | Rana et al. 2020, *Multiplicative Controller Fusion* | Uses a sub-optimal classical controller as a prior for sample-efficient navigation RL plus sim-to-real |
| 16 | A | Colas et al. 2019, *Hitchhiker's Guide to Statistical Comparisons* | Choice of statistical test against the number of seeds; supports your permutation test and power argument |
| 17 | B | Schaul et al. 2016, *Prioritized Experience Replay* | A Rainbow component |
| 18 | B | Bellemare et al. 2017, *Distributional RL (C51)* | A Rainbow component; your C51 head |
| 19 | B | Hester et al. 2018, *DQfD* | Demonstrations bootstrapping DQN: the classic "guided DQN" reference |
| 20 | B | Tai et al. 2017, *Virtual-to-Real DRL for Mapless Navigation* | The seminal LiDAR mapless navigation paper (sparse laser + relative target) |
| 21 | B | Pfeiffer et al. 2018, *Reinforced Imitation for Map-less Navigation* | Demonstration pre-training cut RL time 5× for mapless navigation |
| 22 | B | Cimurs et al. 2022, *Leveraging Expert Demonstration Features* (Sensors) | Expert knowledge used to shape DRL navigation (via the reward, not actions) |
| 23 | C | Agarwal et al. 2022, *Reincarnating RL* | Reusing a sub-optimal policy in value-based RL; more relevant to Paper 2 |
| 24 | C | Tai et al. 2016, *Towards Cognitive Exploration (DQN, depth)* | Early DQN robot exploration; depth camera, not LiDAR |
| 25 | C | Zhelo et al. 2018, *Curiosity-driven Mapless Navigation* | An alternative exploration fix (intrinsic reward); useful in Paper 2's "other remedies" |
| 26 | C | Cimurs et al. 2021, *Goal-Driven Autonomous Exploration* | A DRL local planner inside an exploration stack; general background |

---

## Per-paper overviews

### Tier S

**1. Yin et al. (2023). "A Mapless Local Path Planning Approach Using Deep Reinforcement Learning Framework." *Sensors* 23, 2036 (MDPI).**
File: `A Mapless Local Path Planning Approach Using Deep Reinforcement Learning Framework.pdf`
- **What:** RND3QN, an n-step dueling double DQN with a reward-based ε-greedy schedule and an auxiliary reward, for LiDAR local path planning in dynamic environments. TurtleBot3 Waffle Pi in Gazebo, discrete actions. The abstract reports success rates **174%, 65% and 61% higher than D3QN** on three stages, plus transfer to a real robot.
- **Relation to your project:** the most similar setup published: TurtleBot3, Gazebo, LiDAR, DQN family, D3QN baseline. **Use it to position your paper:** they propose a new variant and compare it with D3QN, typically one run each. You run a **controlled multi-seed comparison of the standard family (DQN → DDQN → D3QN → Rainbow)**, plus the effect of a guide. Read their training budget and evaluation protocol, so you can contrast them in related work.

**2. de Moraes et al. (2023). "Double Deep Reinforcement Learning Techniques for Low Dimensional Sensing Mapless Navigation of Terrestrial Mobile Robots." arXiv:2301.11173** (venue not printed; verify).
File: `24_deMoraes2023_Double_DRL_Low_Dimensional_Sensing_Mapless.pdf`
- **What:** compares DQN against Double DQN with 24 laser samples plus target distance and angle, on a TurtleBot3 in three simulated environments. Double DQN outperforms DQN.
- **Relation:** the closest **algorithm-comparison** precedent. Your study extends it from 2 to 4 algorithms (adding Dueling and Rainbow), adds the guide factor, uses 5 seeds with interval estimates, and tests generalisation across start poses. Compare your DQN vs DDQN result against theirs: agreement, or not, is a discussion point.

**3. Hessel et al. (2018). "Rainbow: Combining Improvements in Deep Reinforcement Learning." AAAI 2018** (copyright line printed; arXiv:1710.02298).
File: `02_Hessel2018_Rainbow.pdf`
- **What:** combines Double Q, prioritized replay, dueling, multi-step, distributional (C51) and NoisyNet into one agent. State of the art on Atari, with ablations showing each component's contribution.
- **Relation:** defines your Rainbow agent and justifies the DQN → DDQN → D3QN → Rainbow ladder. **Key contrast:** Rainbow was tuned for 200M Atari frames, while your budget is about 10–20k robot steps. That's why its behaviour, especially NoisyNet exploration, can differ in your regime.

**4. Han et al. (2023). "Improved Robot Path Planning Method Based on Deep Reinforcement Learning." *Sensors* 23, 5622 (MDPI).**
File: `01_Han2023_Improved_Robot_Path_Planning_DRL_Sensors.pdf`
- **What:** an enhanced DDQN with reduced inputs, a two-branch network, an **expert-experience module that guides early ε-greedy training**, and a revised reward. Faster convergence and shorter paths in simulation and on a real robot.
- **Relation:** the **closest prior use of a guide** in a DQN-family navigation agent. It means "using a heuristic early in training" isn't new: your contribution is the **controlled measurement** of what the guide adds, across algorithms, with seeds. Cite it as the main precedent for the guide.

**5. Smart & Kaelbling (2002). "Effective Reinforcement Learning for Mobile Robots."** (Venue not printed; it's an ICRA 2002 paper, verify.)
File: `08_Smart_Kaelbling2002_Effective_RL_Mobile_Robots.pdf`
- **What:** two-phase learning on a real robot. Phase 1: a supplied controller (hand-coded, or a human on a joystick) drives while Q-learning (HEDGER function approximation) learns passively. Phase 2: RL takes over. Without phase 1, success from 1, 2 and 3 m away was only 46.2%, 25.0% and 18.7% (Table I). With it, the learner matched or beat the demonstrations.
- **Relation:** the **origin of your guide idea**, and your professor's suggested reference. Your decaying guide is a smooth version of their hard phase switch. Their observation that varied demonstrations generalise better supports your 15% guide noise. Cite it in the introduction as motivation: sparse-reward robot RL needs a bootstrap.

**6. Agarwal et al. (2021). "Deep Reinforcement Learning at the Edge of the Statistical Precipice." arXiv:2108.13264** (NeurIPS 2021, verify).
File: `05_Agarwal2021_Statistical_Precipice.pdf`
- **What:** with few runs, point estimates mislead. It recommends interval estimates (stratified bootstrap), performance profiles and the **interquartile mean (IQM)**, and releases the `rliable` library.
- **Relation:** your `analyze.py` reports IQM, bootstrap intervals and per-seed points because of this paper. Note in the paper that with 5 seeds the IQM is close to the mean, and report the intervals anyway.

**7. Fortunato et al. (2018). "Noisy Networks for Exploration." ICLR 2018** (printed).
File: `14_Fortunato2018_NoisyNets.pdf`
- **What:** learned parametric noise on the weights replaces ε-greedy, and improves Atari scores.
- **Relation:** central to your **mechanism**. Your measurement shows untrained networks pick one action for 298/300 probe states, and Rainbow keeps that collapse because NoisyNet's initial noise is small. ε-greedy breaks it, and the guide breaks it for Rainbow. Cite it when explaining why unguided Rainbow may lag at small budgets.

**8. Henderson et al. (2018). "Deep Reinforcement Learning that Matters." AAAI 2018** (copyright line printed).
File: `16_Henderson2018_DeepRL_That_Matters.pdf`
- **What:** DRL results vary hugely with seeds, implementations and hyperparameters, so significance testing and standard reporting are needed.
- **Relation:** justifies **5 seeds**, the fixed shared hyperparameters ("shared, not tuned"), the pre-registration and reporting every run. Cite it in the methods.

### Tier A

**9. van Hasselt, Guez & Silver (2016). "Deep Reinforcement Learning with Double Q-learning." AAAI 2016** (copyright line printed).
File: `11_vanHasselt2016_DoubleDQN.pdf`
- DQN overestimates action values. Separating action *selection* (online network) from *evaluation* (target network) reduces this.
- **Relation:** defines DDQN (`agent_ddqn.py`). Your **Q(s0) against discounted-return log** tests their claim on your task. So far all methods *under*estimate, which is worth discussing.

**10. Wang et al. (2016). "Dueling Network Architectures for Deep Reinforcement Learning."** (Venue not printed; ICML 2016, verify.)
File: `12_Wang2016_DuelingDQN.pdf`
- Separate value and advantage streams, combined as V + A − mean(A). Helps when many actions have similar values.
- **Relation:** defines the D3QN head (`agent_d3qn.py`). Plausibly why D3QN learned stably in your seed 1, since many of your 7 actions have similar value in open space. That's a hypothesis.

**11. Mnih et al. (2013). "Playing Atari with Deep Reinforcement Learning." arXiv:1312.5602** (NIPS Deep Learning Workshop 2013, verify).
File: `10_Mnih2013_DQN_Atari_arXiv.pdf`
- The original DQN: CNN Q-learning with experience replay on raw pixels.
- **Relation:** your baseline. **Also cite Mnih et al. 2015, *Nature* 518, "Human-level control through deep reinforcement learning"**, which introduced the target network you use. It isn't in this folder; add it.

**12. Alexander et al. (2025). "Adaptive emergency response and dynamic crowd navigation for mobile robot using deep reinforcement learning." *Frontiers in Robotics and AI* 12:1612392.**
File: `26_Frontiers2025_Adaptive_Emergency_Response_Crowd_Navigation_DRL.pdf`
- Compares DQN, DDPG and TD3 for crowd and emergency navigation, with a LiDAR-based state, on **TurtleBot3 in ROS 2 Gazebo**. TD3 performed best.
- **Relation:** a **current (2025) TurtleBot3 + ROS 2 comparison paper in a journal**. It shows your topic and setup are publishable now. Your study differs: within the value-based family, with controlled factors and multiple seeds.

**13. Nagaraj & Rao. "Autonomous Navigation and Obstacle Avoidance Using DQN with Turtlebot."** (University of Maryland ENPM690 course report; no year printed.)
File: `09_Nagaraj_ENPM690_DQN_Navigation_Report.pdf`
- A DQN-style agent on TurtleBot3 with LiDAR and moving cylinders. 80% test success (40/50) after 2,700 episodes. One run, different budgets against a reference implementation, and no confidence intervals.
- **Relation:** your professor's reference, and the same scenario type. **Course reports are grey literature;** many journals discourage citing them. Use it as inspiration, or cite it as a technical report only if your professor agrees. Its weaknesses are exactly what your design fixes.

**14. Xie et al. (2018). "Learning with Stochastic Guidance for Navigation." arXiv:1811.10756** (venue not printed; verify).
File: `04_Xie_Learning_with_Stochastic_Guidance_Navigation.pdf`
- In DDPG, a stochastic switch chooses between the agent's exploration and a simple heuristic controller, to reduce early-training variance.
- **Relation:** conceptually **the same as your guide** (a probabilistic choice between the heuristic and the agent), but for continuous control. Cite it next to Han 2023 as guided-exploration prior work.

**15. Rana et al. (2020). "Multiplicative Controller Fusion: Leveraging Algorithmic Priors for Sample-efficient RL and Safe Sim-to-Real Transfer." arXiv:2003.05117** (venue not printed; verify).
File: `03_Rana2020_Multiplicative_Controller_Fusion.pdf`
- Fuses a classical sub-optimal controller with the RL policy, falling back on the prior when the policy is uncertain. Sample-efficient navigation and zero-shot sim-to-real.
- **Relation:** another way to use a hand-written controller. Its prior remains during deployment, whereas your guide only shapes training and evaluation runs without it. Good for the related-work contrast and for Paper 2.

**16. Colas, Sigaud & Oudeyer (2019). "A Hitchhiker's Guide to Statistical Comparisons of RL Algorithms." arXiv:1904.06979** (verify the venue).
File: `06_Colas2019_Hitchhikers_Guide_Statistical_Comparisons.pdf`
- Compares statistical tests by false-positive rate and power against the number of seeds and the effect size.
- **Relation:** supports your choice of a permutation test, and the argument that 5 seeds only detect large effects. Cite it in the statistics paragraph.

### Tier B

**17. Schaul et al. (2016). "Prioritized Experience Replay." ICLR 2016** (printed). File `13_…`: replays surprising transitions more often; a Rainbow component. Cite it when describing Rainbow. Note your observation that PER's β only reaches about 0.46 in 200 episodes.

**18. Bellemare, Dabney & Munos (2017). "A Distributional Perspective on RL." ICML 2017** (printed). File `15_…`: C51, a categorical value distribution. Explains Rainbow's 51-atom head and why its untrained Q(s0) ≈ 25 (the middle of [−75, 125]).

**19. Hester et al. (2018). "Deep Q-learning from Demonstrations." AAAI 2018** (printed). File `21_…`: demonstrations preloaded into prioritized replay, plus a supervised loss. The classic way to guide DQN. Contrast: your guide acts *online* and decays; DQfD uses *offline* demonstrations and a margin loss.

**20. Tai, Paolo & Liu (2017). "Virtual-to-real DRL: Continuous Control of Mobile Robots for Mapless Navigation."** (Printed as arXiv; IROS 2017, verify.) File `17_…`: sparse laser plus relative target, then velocity commands, trained in simulation and moved to a real robot. The **seminal mapless LiDAR navigation formulation**, which your state design (LiDAR sectors + goal distance and angle) follows.

**21. Pfeiffer et al. (2018). "Reinforced Imitation: Sample Efficient DRL for Map-less Navigation by Leveraging Prior Demonstrations."** (Printed as arXiv; IEEE RA-L 2018, verify.) File `22_…`: imitation pre-training, then RL fine-tuning, with RL time cut **5×**. Supports "prior knowledge speeds up navigation RL", via pre-training rather than an online guide.

**22. Cimurs & Merchán-Cruz (2022). "Leveraging Expert Demonstration Features for DRL in Floor Cleaning Robot Navigation." *Sensors* 22, 7750.** File `Leveraging Expert Demonstration Features for Deep.pdf`: expert features build the reward function. Expert knowledge enters through the *reward*, where yours enters through *actions*. A useful contrast in related work.

### Tier C

**23. Agarwal et al. (2022). "Reincarnating RL."** File `07_…`: transfers a sub-optimal policy into a value-based agent. More relevant to **Paper 2**: your guide is a sub-optimal policy whose knowledge the agent inherits.

**24. Tai & Liu (2016). "Towards Cognitive Exploration through DRL for Mobile Robots."** File `18_…`: an early DQN robot with depth-camera input, trained in simulation and tested in the real world. Historical background for "DQN on mobile robots".

**25. Zhelo et al. (2018). "Curiosity-driven Exploration for Mapless Navigation with DRL."** File `19_…`: intrinsic curiosity reward for mapless navigation. An **alternative remedy for weak exploration**. Cite it in Paper 2's "other exploration fixes", or in Paper 1's discussion of NoisyNet's weakness.

**26. Cimurs, Suh & Lee (2021). "Goal-Driven Autonomous Exploration Through DRL."** (Printed as arXiv; IEEE RA-L 2022, verify.) File `20_…`: a DRL local planner (TD3) inside an exploration stack. General background on DRL navigation in ROS and Gazebo.

---

## How the literature shapes your paper

**What's already known:**
- DQN-family methods work for LiDAR mapless TurtleBot3 navigation (Yin 2023; de Moraes 2023; Alexander 2025).
- DDQN beats DQN there (de Moraes 2023).
- Heuristics and demonstrations speed up navigation RL (Smart & Kaelbling 2002; Xie 2018; Han 2023; Pfeiffer 2018; DQfD).

**The gap your paper fills (verify with a final search before claiming it):**
- No study found **compares the full DQN → DDQN → D3QN → Rainbow ladder under one controlled protocol** on TurtleBot3 / ROS 2.
- None does it **with multiple seeds and interval estimates** (Henderson 2018; Agarwal 2021 show why this matters).
- None **crosses the algorithm with a scripted guide.**
- None **explains** the interaction with a measured mechanism (NoisyNet's initial action collapse; Fortunato 2018).

**Suggested related-work structure:**
1. DRL mapless navigation (Tai 2017, Zhelo 2018, Cimurs 2021).
2. DQN-family methods for TurtleBot3 navigation (Yin 2023, de Moraes 2023, Alexander 2025).
3. Guiding RL with prior controllers and demonstrations (Smart & Kaelbling 2002, Xie 2018, Rana 2020, Han 2023, DQfD, Pfeiffer 2018).
4. Reliable evaluation of DRL (Henderson 2018, Colas 2019, Agarwal 2021).

**Missing from the folder (add before writing):**
- Mnih et al. 2015 (*Nature*, DQN with target network).
- Sutton & Barto 2018 (*Reinforcement Learning: An Introduction*), for basic definitions.
- Optionally, the TurtleBot3 DRL navigation repo you based the world on (ROBOTIS / turtlebot3_drlnav), cited as software.

---

## Novelty check for the DQN comparison (2026-11-16, focused search)

**How it was done:**
- About 40 queries through web search, OpenAlex and Crossref; Semantic Scholar was rate-limited and MDPI full texts were blocked. Search done by a sub-agent.
- The 3 closest hits were re-checked by hand on arXiv and Crossref.
- **Not found ≠ does not exist.** IEEE Xplore and Chinese-language venues couldn't be searched directly.

### Closest papers (MUST position against)
| Paper | What they did | Difference from ours |
|---|---|---|
| **Quinones-Ramirez, Rios-Martinez, Uc-Cetina 2023**, *Robot path planning using deep reinforcement learning*, arXiv 2302.09120 (abstract verified) | **D3QN vs Rainbow** for obstacle avoidance and goal navigation in simulation. Per the sub-agent's full-text read: TurtleBot2, Gazebo, depth images; 1,500 / 25,000 episodes; **Rainbow beat D3QN**; single runs, no seeds | No DQN or DDQN arms, no guide, depth instead of LiDAR, **a much larger budget**. Its "Rainbow wins" result vs our "unguided Rainbow fails at 200 episodes" fits a **budget-dependent** explanation. Discuss it explicitly |
| **Hu, Zhou, Ho 2024**, *Mobile Robot Navigation Based on Noisy N-Step Dueling Double DQN and PER*, Electronics 13(12):2423, doi 10.3390/electronics13122423 (verified via Crossref) | Proposes PER-n2D3QN: noisy + n-step + dueling + double + PER, i.e. **Rainbow without C51**, in ROS/Gazebo, static and dynamic | A new method, not a controlled comparison; baselines unknown (full text blocked: **check them**). No guide factor |
| **Yin et al. 2023**, RND3QN, Sensors 23(4):2036 | An n-step D3QN variant vs D3QN; TurtleBot3, LiDAR, turtlebot3 stage worlds; sim-to-real | A new variant; no Rainbow, no guide |
| **de Moraes et al. 2023**, arXiv 2301.11173 | DQN vs DDQN, TurtleBot3 Burger, Gazebo, 24 lasers | 2 variants; no seeds or statistics; no guide |
| **Han et al. 2023**, Sensors 23(12):5622 | An expert-experience module inside ε-greedy for **one** DDQN | Guide in one algorithm only, not a factorial |
| Others (medium overlap) | Deguale et al. 2024 (Sensors); Chen et al. 2024 (Appl. Sci.); Gök 2024; Sallam et al. 2025 (unverified); Marchesini & Farinelli ICRA 2020 (3 seeds); Cheng et al. SPIE 2023 (DWA-assisted DQL) | 2–3 variants or one guided learner each |

**Guidance literature to cite for the guide design:**
- Xie et al. ICRA 2018 (training wheels / AsDDPG);
- Uchendu et al. ICML 2023 (Jump-Start RL: the guide's role is phased out);
- Fernández & Veloso AAMAS 2006 (π-reuse);
- Cheng et al. NeurIPS 2021 (HuRL).

**For the NoisyNet mechanism:**
- Clark et al. ICML 2025, *Beyond The Rainbow* (verified). Per the sub-agent, its appendix reports NoisyNet under-exploring where ε-greedy succeeded, on Atari. **Verify that appendix before citing.**
- Obando-Ceron & Castro ICML 2021, *Revisiting Rainbow*.
- van Hasselt, Hessel & Aslanides NeurIPS 2019, *When to use parametric models in RL?* (data-efficient Rainbow; title and venue verified).

### Verdict
**Already done by others** (don't claim as new):
- DQN vs DDQN on TurtleBot3 / Gazebo;
- D3QN-family variants with PER, n-step or noisy layers in TurtleBot3 stage worlds;
- Rainbow vs D3QN in Gazebo (with Rainbow winning, at a large budget);
- a heuristic or expert guide inside a single DQN learner.

**Not found anywhere** (candidate contributions; phrase them as "to our knowledge"):
1. All four (DQN, DDQN, D3QN, full Rainbow) under **one identical** TurtleBot3 + LiDAR + dynamic-obstacle setup.
2. **The algorithm × decaying-guide factorial**, and the **interaction** (the guide rescues Rainbow but doesn't help ε-greedy D3QN). Confidence medium-high.
3. **The mechanism:** measured untrained-network action collapse, and NoisyNet's exploration failure in robot navigation.
4. **Rigour:** pre-registration, 5 seeds, bootstrap / IQM intervals, unseen start poses. None of the papers read in full reports more than 3 seeds or bootstrap intervals.

**Main scientific risk:** our "unguided Rainbow fails" result conflicts on its surface with Quinones-Ramirez (Rainbow wins) and with NoisyNet's original claims. Frame it as a **low-budget regime effect** (200 episodes vs their 25k), and support it with the mechanism.

**To do before submission:**
- get the full texts of Hu 2024, Yin 2023 and Sallam 2025 (check their baselines);
- search IEEE Xplore directly for "Rainbow" + "TurtleBot";
- read Quinones-Ramirez's setup and budget closely;
- check Clark 2025's appendix.
