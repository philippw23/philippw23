# Hi, I'm Philipp 👋

I work on **robot learning, perception and machine learning**: reinforcement learning for robot arms and drones, vision-language models for medical imaging, and real-time computer vision.

M.Sc. in Robotics, Cognition & Intelligence from **TUM**, with a B.Sc. in Mechanical Engineering. I'm currently a working student in automotive integration at ARRK Engineering.

---

## 🎓 Master's thesis: LACE

**[Lesion-Grounded Vision-Language Classification of Bone Tumor Malignancy](https://github.com/philippw23/LACE)** · 6 months · solo

Radiology reports say *where* a tumour is and *what* it looks like, but standard image-text pretraining ignores the *where*. I developed **LACE** (Lesion-Aligned Contrastive Embedding), a pretraining method that ties report text to the lesion itself, and used it to classify bone tumours as benign, intermediate or malignant from X-rays.

**Result:** LACE beat every baseline in 10-fold cross-validation: **53.8% vs. 52.0% macro-F1** (3-class) and **75.9% vs. 72.5% macro-F1** (benign vs. malignant), with external testing on the public BTXRD dataset.

- **Method:** adapts a BiomedCLIP ViT-B/16 with LoRA. A learned mask-token decoder predicts the lesion segmentation from patch tokens. A **two-stage curriculum** first grounds the decoder on the lesion (Dice + orthogonality losses), then switches on image-text alignment.
- **Data:** private clinical X-ray dataset with German radiology reports. I built the full pipeline: report cleaning and translation, phrase extraction with Qwen2.5-7B, and patient-level stratified splits with no leakage.
- **Evaluation:** compared against BiomedCLIP, CheXFound (DINO+iBOT), GLoRIA and a frozen ImageNet ViT. Every method gets the same frozen-encoder + MLP head and the same patient-grouped folds.
- **Stack:** PyTorch · LoRA · SLURM multi-GPU training · W&B sweeps

---

## Featured projects

| Project | Team | What it is |
|---|---|---|
| [**UR5e: IK vs. RL**](https://github.com/philippw23/robot_arm-rl_vs_ik) · *ongoing* | solo | A UR5e arm in MuJoCo reaching targets three ways: inverse kinematics from scratch, SAC from scratch, and **residual RL** on top of IK. Residual RL keeps IK's 100% success and 0.01 mm precision while reaching faster, and stays robust to sensor noise, model error and unseen targets. |
| [**Learning-based coverage path planning**](https://github.com/philippw23/tum-adlr-ss25-03) | 2 people | A drone has to explore and cover an **unknown 2D environment** while avoiding obstacles. We built the simulation and trained agents on a CNN over the drone's field of view and multi-scale maps, with a 13-level curriculum and several reward designs. **DQN reached up to 90% coverage**, well ahead of SAC with continuous actions. |
| [**Bone tumour classification**](https://github.com/farisd16/bone-tumour-classification) | 4 people | TUM research internship on **extreme class imbalance** in 7-class bone tumour X-ray classification (BTXRD). Synthetic minority-class X-rays **improved macro-F1 by 3%**. I implemented and tuned the ResNet baseline, generated synthetic data with a **conditional StyleGAN2-ADA** (with a teammate; the other pair used Stable Diffusion), tuned the ablation runs with synthetic data, and helped with data curation. |
| [**Solar System AR**](https://github.com/philippw23/Solar-System-Augmented-Reality-Project) | 4 people | Real-time marker-based AR in Godot 4: planets are anchored on detected markers from a live camera or video. I built the **marker tracking** with OpenCV and handled the **3D planet meshes** and their placement, in C++ as a native GDExtension. |
| [**RL projects**](https://github.com/philippw23/RL-projects) | solo | Small, readable RL implementations in Gymnasium: DQN on CartPole, tabular Q-learning on Blackjack. |

**Smaller projects:** [Chess](https://github.com/philippw23/Chess): a Pygame chess game with a self-written engine (full rules incl. castling, en passant, promotion) and a CPU opponent using alpha-beta search · [Advent of Code 2025](https://github.com/philippw23/Advent-of-Code-2025)

## Currently building

- 🎰 **Roguelike roulette game**: a roulette roguelike in development for a commercial release on Steam (closed source)
- ✋ **[Face + hand tracker](https://github.com/philippw23/TODO)**: <!-- TODO: repo name --> real-time face tracking, now adding hand tracking with gesture controls and occlusion handling.- 🦾 **[UR5e: IK vs. RL](https://github.com/philippw23/robot_arm-rl_vs_ik)**: extending the benchmark (see the featured table above)
- 🤖 **More RL experiments**: small game environments and agents

**Next up:** 🚗 a learning project on [nuScenes](https://www.nuscenes.org/), the autonomous-driving dataset, to get hands-on with multi-sensor perception

## Tech

- **ML / RL:** PyTorch · Gymnasium · Stable-Baselines3 (DQN, PPO, SAC) · Hugging Face (diffusers, LoRA) · StyleGAN2-ADA · W&B
- **Robotics / Sim:** MuJoCo · kinematics & control
- **Vision / AR:** OpenCV · Godot 4 · C++ (GDExtension)
- **Tooling:** Python · C/C++ · Git · SLURM
- **AI-assisted development:** Claude Code · Codex

## Contact

✉️ [philipp.wiese23@gmail.com](mailto:philipp.wiese23@gmail.com) · [LinkedIn](https://www.linkedin.com/in/pjmwiese)
