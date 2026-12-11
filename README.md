# W2P · From World Dynamics to Task Progress

**Task-State World Models for Embodied Decision-Making**

An agent can walk past the chair it was asked to find even after reaching it. W2P studies how an embodied agent can tell that an instruction is complete. It tracks progress across actions and observations, then uses that state to decide when to stop and what to do next. [Project page](https://zipmunk.github.io/w2p/) · [Paper on arXiv](https://arxiv.org/abs/2612.03548)

**Authors** — Peng-zhe Mao, Yu-Wei Zhan, Qihe Pan, Xiao-Qian Liu, Zhen-Duo Chen, Xin Luo, Wenzheng Chen, and Xin-Shun Xu.

## How the model decides

W2P encodes the instruction once per episode. After each action, it updates a latent task state using the previous state, the executed action, and the new visual observation. Two queries read that state. One estimates completion and the other scores possible next actions. Training includes trajectories that reach the goal and then leave it, giving the model examples of a missed stopping opportunity.

![Task-state update, stop and action decisions, and the three training stages](https://zipmunk.github.io/w2p/w2p-assets/method-overview.png)

[View the method on the project page](https://zipmunk.github.io/w2p/#method) · [Open the original figure (PDF)](figure_2.pdf)

## Selected results

The paper reports the following comparisons with BEEA on unseen navigation validation scenes. SPL is success weighted by path length. “Reached but failed” is the share of trajectories that reached the goal region but ended unsuccessfully.

| Benchmark | SPL · BEEA | SPL · W2P | Reached but failed · BEEA | Reached but failed · W2P |
|---|---:|---:|---:|---:|
| R2R | 60 | 63 | 11.58% | 7.16% |
| REVERIE | 37.28 | 37.81 | 9.28% | 5.03% |

The project page includes navigation and scene question answering results, zero-shot transfer, ablations, and illustrated trajectories. [Evaluation tables](https://zipmunk.github.io/w2p/#results) · [Qualitative examples](https://zipmunk.github.io/w2p/#examples)

## Repository contents

This repository hosts the static research website, WebP illustrations, and PDF figures. The project page lists the model code as forthcoming. To preview the site locally, open `index.html` in a browser or serve the repository root with Python.

```shell
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`. The page uses relative paths for its figures and requires no build step.
