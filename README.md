<h1 align="center">HAGAS: Hierarchically-Adaptive Global-Local Grouping for Multi-Agent Reinforcement Learning in Urban Mobility Resource Rebalancing</h1>

<p align="center">
  <a href="https://farshidnooshi.github.io/">Farshid Nooshi</a>, Suining He
</p>

<p align="center">
  <em>ACM SIGSPATIAL 2026</em>
</p>

<p align="center">
  Paper (coming soon)
  &nbsp;|&nbsp;
  <a href="https://arxiv.org/abs/2507.20377">Workshop Version (UrbComp 2025)</a>
</p>

<p align="center">
  <img src="assets/hagas_overview.png" alt="Overview of the HAGAS framework" width="100%">
</p>

## About

Official repository for **HAGAS: Hierarchically-Adaptive Global-Local Grouping
for Multi-Agent Reinforcement Learning in Urban Mobility Resource Rebalancing**,
accepted at the 34th ACM SIGSPATIAL International Conference on Advances in
Geographic Information Systems (SIGSPATIAL '26), Riverside, CA, USA.

HAGAS treats geospatial regions as agents and rebalances shared mobility
resources (bikes, e-scooters) with a **global-local hierarchy**:

- **Trunk-head co-learning:** a shared trunk network learns city-level mobility
  patterns, while lightweight local policy heads give group-level specialization.
- **Drift-aware adaptive grouping:** each agent's recent state-action-reward
  trajectory is encoded into an embedding; regions with similar embeddings share
  a policy head, and groups are split or merged as mobility patterns drift.
- **Learnable ID embeddings:** capture intra-group differences instead of plain
  parameter copying.

Experiments on station-based bike sharing (NYC) and dockless e-scooter sharing
(Austin), with nearly **1.5M trips** in total, show that HAGAS consistently
improves service availability and overall allocation quality over
state-of-the-art approaches.

## Abstract

Spatio-temporal allocation of urban shared mobility resources (e.g., shared
bikes, e-scooters, and ride-hailing vehicles) is crucial for balancing mobility
demand (e.g., bike or e-scooter pick-ups) and supply (e.g., available bikes or
scooters) in spacious, urban environments. We present HAGAS, a multi-agent
reinforcement learning (MARL) framework that enables *hierarchical*, *adaptive*,
and *scalable* policy sharing for city-scale mobility resource allocation.
HAGAS particularly focuses on addressing two important research challenges:
(1) global-local adaptability, i.e., how to adjust parameter sharing of agent
policy (e.g., shared distribution decision strategies of bikes across
geospatial regions that are treated as *agents*) as regional mobility patterns
change or drift over time, while preserving local specialization; and
(2) global-local scalability, i.e., how to coordinate many agents in spacious
urban spaces without training and maintaining individual policy for different
regions.

To address these challenges, HAGAS adopts a global-local hierarchical structure
across a trunk network and heads: a shared backbone trunk network learns the
global, city-level mobility patterns, while the light-weight policy heads
enable local, group-level specialization, and the two are co-learned. To
adaptively decide when and how to share the policy heads, HAGAS transforms and
learns each agent's experience based on its trajectory embeddings, i.e., a
vector representation of its recent state-action-reward evolution, and performs
drift-aware agent grouping with adaptive split-merge operations. Regions with
similar trajectory embeddings share a policy head, while regions with diverging
trajectories are split to retain local specialization. Furthermore, HAGAS
establishes learnable identity embeddings to capture intra-group differences
instead of direct parameter sharing. Taking urban micromobility sharing as
instances, we have performed extensive experiments based on datasets of
station-based bike and dockless electric scooter sharing services from New York
City (NYC) and City of Austin that involve nearly 1.5M trips in total. We have
demonstrated that thanks to our hierarchically-adaptive global-local grouping,
HAGAS consistently improves service availability and overall allocation quality
compared with state-of-the-art approaches.

## Code

The code and additional experimental materials have **not been released yet**.
They are being prepared and will be published in this repository.

## Citation

If you find this work useful, please cite our paper:

```bibtex
@inproceedings{nooshi2026hagas,
  title={Hierarchically-Adaptive Global-Local Grouping for Multi-Agent Reinforcement Learning in Urban Mobility Resource Rebalancing},
  author={Nooshi, Farshid and He, Suining},
  booktitle={Proceedings of the 34th ACM SIGSPATIAL International Conference on Advances in Geographic Information Systems},
  year={2026}
}
```

The earlier workshop version:

```bibtex
@article{nooshi2025hagps,
  title={Multi-Agent Reinforcement Learning for Dynamic Mobility Resource Allocation with Hierarchical Adaptive Grouping},
  author={Nooshi, Farshid and He, Suining},
  journal={arXiv preprint arXiv:2507.20377},
  year={2025}
}
```
