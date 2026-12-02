---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I work at the intersection of **optimization**, **control theory** and **statistics**, with applications in **robotics** and data-driven decision making.
I am at the Technical University of Munich (TUM); before that I was a postdoc in decision and control at KTH Stockholm and at Helmholtz Munich, and I hold a PhD in statistics from LMU Munich.

<figure style="margin:1.5em 0;text-align:center">
<svg viewBox="0 0 720 640" role="img" aria-label="Research map: optimization, control and statistics, with projects at their intersections" style="width:100%;max-width:720px;font-family:inherit">
  <circle cx="360" cy="220" r="200" fill="#2a78b5" fill-opacity="0.10" stroke="#2a78b5" stroke-width="2"/>
  <circle cx="260" cy="393" r="200" fill="#c8553d" fill-opacity="0.10" stroke="#c8553d" stroke-width="2"/>
  <circle cx="460" cy="393" r="200" fill="#3d8c5a" fill-opacity="0.10" stroke="#3d8c5a" stroke-width="2"/>
  <g font-size="18" font-weight="bold" text-anchor="middle">
    <text x="360" y="68" fill="#2a78b5">Optimization</text>
    <text x="190" y="622" fill="#c8553d">Control &amp; robotics</text>
    <text x="530" y="622" fill="#3d8c5a">Statistics &amp; learning</text>
  </g>
  <g font-size="12.5" text-anchor="middle" fill="#333">
    <!-- optimization only -->
    <text x="360" y="105">global &amp; bilevel optimization,</text>
    <text x="360" y="120">zero-order methods</text>
    <!-- optimization + control -->
    <text x="240" y="235">CBO for robotics</text>
    <text x="240" y="250">(RSS 2026),</text>
    <text x="240" y="265">safe trajectory opt.</text>
    <text x="240" y="280">(RA-L 2026)</text>
    <!-- optimization + statistics -->
    <text x="480" y="235">bilevel CB2O,</text>
    <text x="480" y="250">Bayesian opt. for</text>
    <text x="480" y="265">model selection</text>
    <!-- all three -->
    <text x="360" y="297" font-weight="bold">control theory</text>
    <text x="360" y="312" font-weight="bold">for neural nets</text>
    <text x="360" y="327" font-weight="bold">(AISTATS 2025)</text>
    <text x="360" y="350" font-weight="bold">multi-level optimization</text>
    <text x="360" y="365" font-weight="bold">with RL and Bayesian</text>
    <text x="360" y="380" font-weight="bold">optimization (ReinBo)</text>
    <!-- control + statistics -->
    <text x="360" y="447">inference for control,</text>
    <text x="360" y="462">opinion dynamics,</text>
    <text x="360" y="477">sparse-reward RL</text>
    <text x="360" y="492">(ICML 2019),</text>
    <text x="360" y="507">observers</text>
    <!-- control only -->
    <text x="150" y="372" font-weight="bold">trained in</text>
    <text x="155" y="388">nonlinear control, MPC,</text>
    <text x="155" y="403">formal methods, LMIs,</text>
    <text x="155" y="418">constrained optimization,</text>
    <text x="155" y="433">networked control,</text>
    <text x="155" y="448">power systems,</text>
    <text x="155" y="463">PDE control, soft robotics</text>
    <text x="185" y="491" font-weight="bold">robot hardware</text>
    <text x="185" y="507">Franka Panda, Unitree Z1,</text>
    <text x="185" y="522">quadrupeds, G1 humanoid</text>
    <!-- statistics only -->
    <text x="562" y="425">causal discovery,</text>
    <text x="562" y="440">domain generalization</text>
  </g>
</svg>
</figure>

**Robot hardware experience:** Franka Panda (ROS1, force and impedance control), Unitree Z1 arm, Unitree quadrupeds and Unitree G1 humanoid (calibration with motion capture); simulation with MuJoCo.

## Selected work

**Optimization, control and learning together**
- Multi-objective output feedback optimization and adaptive control of neural networks, AISTATS 2025 [[M-HOF-Opt]](https://arxiv.org/pdf/2403.13728.pdf)
- Multi-level optimization over mixed discrete-continuous spaces with reinforcement learning and Bayesian optimization [[ReinBo]](https://link.springer.com/chapter/10.1007/978-3-030-43823-4_7)

**Optimization and control for robotics**
- Consensus-based global optimization for robotics, RSS 2026 [[paper]](https://arxiv.org/abs/2602.06868)
- Safe, uncertainty-aware robot-environment interaction with trajectory optimization, IEEE RA-L 2026 [[SURE]](https://arxiv.org/abs/2602.06864)
- Zero-order optimization derived from the Bayesian learning rule, ICRA 2026 Workshop on Optimization for Robotics

**Optimization and statistics**
- Non-convex bilevel optimization with consensus-based particle methods, and its convergence [[CB2O]](https://arxiv.org/abs/2605.19667)
- Multi-objective Bayesian optimization for model selection under domain shift [[RFMS]](https://link.springer.com/chapter/10.1007/978-3-030-29516-5_48)

**Control and statistics**
- Learning-based nonlinear observer design [[KKL observer]](https://arxiv.org/pdf/2210.01476.pdf); learning opinion dynamics [[IFAC]](https://people.kth.se/~kallej/papers/network_ifac23xing.pdf); robust tube MPC [[code]](https://github.com/smilesun/tube_mpc)
- Inference for control with probabilistic graphical models [[tutorial]](https://ieeexplore.ieee.org/document/9003114)
- Exploration in reinforcement learning with sparse reward, ICML 2019 [[maxEntropy]](http://proceedings.mlr.press/v97/zhao19d/zhao19d.pdf)

**Statistics and causality**
- Solution space of causal discovery with unobserved confounding [[paper]](https://arxiv.org/pdf/2503.09194); causal domain generalization [[HDUVA]](https://arxiv.org/pdf/2101.09436.pdf)
- Functional data analysis [[mlrFDA]](https://arxiv.org/pdf/1911.07511.pdf); multi-parameter persistent homology [[code]](https://github.com/smilesun/multi_parameter_persistence_homology_path_learning)

Full list: [Google Scholar](https://scholar.google.de/citations?user=FnWKUqYAAAAJ&hl=en).

## Software and teaching

Open-source research software with a planned architecture: [DomainLab](https://github.com/marrlab/DomainLab) (domain generalization) and [causalSpyne](https://github.com/marrlab/causalspyne) (causal data synthesis); more on [GitHub](https://github.com/smilesun). I teach *Fundamental Algorithms* (C++) at TUM and review for ICML, ICLR and NeurIPS.

In my free time I enjoy nature with friends, table tennis, badminton, swimming and martial arts.
