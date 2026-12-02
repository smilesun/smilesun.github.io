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
  <g font-size="12.5" fill="#333">
    <!-- optimization only -->
    <text x="245" y="98">– global &amp; constrained optimization</text>
    <text x="245" y="115">– swarm-based multimodal optimization</text>
    <text x="245" y="132">– bilevel optimization: CB2O (arXiv 2026)</text>
    <text x="245" y="149">– zero-order optimization (ICRA-W 2026)</text>
    <!-- optimization + control -->
    <text x="176" y="238">– CBO for robotics</text>
    <text x="186" y="253">(RSS 2026)</text>
    <text x="176" y="268">– safe trajectory opt.</text>
    <text x="186" y="283">(RA-L 2026)</text>
    <!-- optimization + statistics -->
    <text x="432" y="238">– Bayesian opt. for</text>
    <text x="442" y="253">model selection</text>
    <text x="442" y="268">(IntelliSys 2019)</text>
    <!-- all three -->
    <text x="297" y="300" font-weight="bold">– control theory</text>
    <text x="307" y="315" font-weight="bold">for neural nets</text>
    <text x="307" y="330" font-weight="bold">(AISTATS 2025)</text>
    <text x="297" y="352" font-weight="bold">– multi-level optimization</text>
    <text x="307" y="367" font-weight="bold">with RL and Bayesian</text>
    <text x="307" y="382" font-weight="bold">optimization: ReinBo</text>
    <text x="307" y="397" font-weight="bold">(ECML-W 2019)</text>
    <!-- control + statistics -->
    <text x="308" y="434" font-size="11.5">– variational inference</text>
    <text x="318" y="447.5" font-size="11.5">for deep RL (SSCI 2019)</text>
    <text x="308" y="461" font-size="11.5">– nonlinear observers</text>
    <text x="318" y="474.5" font-size="11.5">(ACC 2023)</text>
    <text x="308" y="488" font-size="11.5">– sparse-reward RL</text>
    <text x="318" y="501.5" font-size="11.5">(ICML 2019)</text>
    <text x="308" y="515" font-size="11.5">– opinion dynamics</text>
    <text x="318" y="528.5" font-size="11.5">(IFAC 2023)</text>
    <!-- control only -->
    <text x="95" y="380" font-weight="bold">trained in</text>
    <text x="95" y="396">– nonlinear control, MPC</text>
    <text x="95" y="411">– formal methods, LMIs</text>
    <text x="95" y="426">– networked control</text>
    <text x="95" y="441">– power systems</text>
    <text x="95" y="456">– PDE control</text>
    <text x="95" y="471">– soft robotics</text>
    <text x="130" y="496" font-weight="bold">robot hardware</text>
    <text x="130" y="512">– Franka Panda</text>
    <text x="130" y="527">– Unitree Z1, quadrupeds</text>
    <text x="130" y="542">– Unitree G1 humanoid</text>
    <!-- statistics only -->
    <text x="500" y="385">– causal discovery</text>
    <text x="510" y="400">(arXiv 2025)</text>
    <text x="500" y="415">– domain generalization</text>
    <text x="510" y="430">(ICLR-W 2021)</text>
    <text x="500" y="445">– distribution shift</text>
    <text x="510" y="460">(NeurIPS-W 2019)</text>
    <text x="360" y="622" text-anchor="middle" fill="#777">-W: workshop paper</text>
  </g>
</svg>
</figure>

**Robot hardware experience:** Franka Panda (ROS1, force and impedance control), Unitree Z1 arm, Unitree quadrupeds and Unitree G1 humanoid (calibration with motion capture); simulation with MuJoCo.

## Selected work

**Optimization, control and learning together**
- Multi-objective output feedback optimization and adaptive control of neural networks, AISTATS 2025 [[M-HOF-Opt]](https://arxiv.org/pdf/2403.13728.pdf)
- Multi-level optimization over mixed discrete-continuous spaces with reinforcement learning and Bayesian optimization, ECML PKDD 2019 workshop [[ReinBo]](https://link.springer.com/chapter/10.1007/978-3-030-43823-4_7)

**Optimization and control for robotics**
- Consensus-based global optimization for robotics, RSS 2026 [[paper]](https://arxiv.org/abs/2602.06868)
- Safe, uncertainty-aware robot-environment interaction with trajectory optimization, IEEE RA-L 2026 [[SURE]](https://arxiv.org/abs/2602.06864)

**Optimization**
- Non-convex bilevel optimization with consensus-based particle methods, and its convergence, arXiv 2026 [[CB2O]](https://arxiv.org/abs/2605.19667)
- Zero-order optimization derived from the Bayesian learning rule, ICRA 2026 Workshop on Optimization for Robotics

**Optimization and statistics**
- Multi-objective Bayesian optimization for model selection under distribution shift, IntelliSys 2019 [[RFMS]](https://link.springer.com/chapter/10.1007/978-3-030-29516-5_48)

**Control and statistics**
- Learning-based nonlinear observer design, ACC 2023 [[KKL observer]](https://arxiv.org/pdf/2210.01476.pdf); learning opinion dynamics, IFAC 2023 [[paper]](https://people.kth.se/~kallej/papers/network_ifac23xing.pdf); robust tube MPC [[code]](https://github.com/smilesun/tube_mpc)
- Variational inference and probabilistic graphical models for deep reinforcement learning, IEEE SSCI 2019 [[tutorial]](https://ieeexplore.ieee.org/document/9003114)
- Exploration in reinforcement learning with sparse reward, ICML 2019 [[maxEntropy]](http://proceedings.mlr.press/v97/zhao19d/zhao19d.pdf)

**Statistics and causality**
- Solution space of causal discovery with unobserved confounding, arXiv 2025 [[paper]](https://arxiv.org/pdf/2503.09194); domain generalization, ICLR 2021 RobustML workshop [[HDUVA]](https://arxiv.org/pdf/2101.09436.pdf)
- Assessment of deep neural networks under distribution shift, NeurIPS 2019 medical imaging workshop and arXiv 2019 [[paper]](https://arxiv.org/pdf/1906.02972.pdf)
- Functional data analysis [[mlrFDA]](https://arxiv.org/pdf/1911.07511.pdf); multi-parameter persistent homology [[code]](https://github.com/smilesun/multi_parameter_persistence_homology_path_learning)

Full list: [Google Scholar](https://scholar.google.de/citations?user=FnWKUqYAAAAJ&hl=en).

## Software and teaching

Open-source research software with a planned architecture: [DomainLab](https://github.com/marrlab/DomainLab) (domain generalization) and [causalSpyne](https://github.com/marrlab/causalspyne) (causal data synthesis); more on [GitHub](https://github.com/smilesun). I teach *Fundamental Algorithms* (C++) at TUM and review for ICML, ICLR and NeurIPS.

In my free time I enjoy nature with friends, table tennis, badminton, swimming and martial arts.
