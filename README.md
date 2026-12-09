# Hi, I'm Philipp 👋

I build learning systems that have to work in the real world: **reinforcement learning for robots and drones**, **medical computer vision**, and **real-time vision / AR**.

<!-- TODO: one line on where you are, e.g. "M.Sc. student at TUM, looking for <internship / role> in <field>." -->

---

## 🎓 Master's thesis: LACE

**[Lesion-Grounded Vision-Language Classification of Bone Tumor Malignancy](https://github.com/philippw23/LACE)** · 6 months · solo

Radiology reports say *where* a tumour is and *what* it looks like, but standard image-text pretraining ignores the *where*. I developed **LACE** (Lesion-Aligned Contrastive Embedding), a pretraining method that ties report text to the lesion itself, and used it to classify bone tumours as benign, intermediate or malignant from X-rays.

- **Method:** adapts a BiomedCLIP ViT-B/16 with LoRA. A learned mask-token decoder predicts the lesion segmentation from patch tokens. A **two-stage curriculum** first grounds the decoder on the lesion (Dice + orthogonality losses), then switches on image-text alignment.
- **Data:** private clinical X-ray dataset with German radiology reports. I built the full pipeline: report cleaning and translation, phrase extraction with Qwen2.5-7B, and patient-level stratified splits with no leakage.
- **Evaluation:** compared against BiomedCLIP, CheXFound (DINO+iBOT), GLoRIA and a frozen ImageNet ViT. Every method gets the same frozen-encoder + MLP head, 10-fold patient-grouped cross-validation, and an **external test on the public BTXRD dataset**.
- **Stack:** PyTorch · LoRA · SLURM multi-GPU training · W&B sweeps

<!-- TODO: add the headline result, e.g. "LACE reaches X AUROC vs. Y for the best baseline on BTXRD", and a t-SNE or mask figure -->

---

## Featured projects

| Project | Team | What it is |
|---|---|---|
| [**UR5e: IK vs. RL**](https://github.com/philippw23/robot_arm-rl_vs_ik) · *ongoing* | solo | A UR5e arm in MuJoCo reaching targets three ways: inverse kinematics from scratch, SAC from scratch, and **residual RL** on top of IK. Residual RL keeps IK's 100% success and 0.01 mm precision while reaching faster, and stays robust to sensor noise, model error and unseen targets. |
| [**Drone RL**](https://github.com/philippw23/tum-adlr-ss25-03) | 2 people | TUM *Advanced Deep Learning for Robotics* project. <!-- TODO: task, simulator, algorithm, headline result --> |
| [**Bone tumour classification**](https://github.com/farisd16/bone-tumour-classification) | 4 people | TUM *Applied Deep Learning in Medicine* research project on **class imbalance** in 7-class bone tumour X-ray classification (BTXRD). We generated synthetic minority-class X-rays with a **conditional StyleGAN2-ADA** and a **LoRA-fine-tuned Stable Diffusion** model, and compared them against weighted/focal loss, augmentation and SupCon pretraining. <!-- TODO: your part + result --> |
| [**Solar System AR**](https://github.com/philippw23/Solar-System-Augmented-Reality-Project) | 4 people | Marker-based AR in Godot 4 with a custom C++ GDExtension. OpenCV detects the markers and places 3D planets with labels, from a live camera or a video file. <!-- TODO: your part --> |
| [**RL projects**](https://github.com/philippw23/RL-projects) | solo | Small, readable RL implementations in Gymnasium: DQN on CartPole, tabular Q-learning on Blackjack. |

**Smaller projects:** [Chess](https://github.com/philippw23/Chess): a Pygame chess game with a self-written engine (full rules incl. castling, en passant, promotion) and a CPU opponent using alpha-beta search · [Advent of Code 2025](https://github.com/philippw23/Advent-of-Code-2025)

## Currently building

- 🎰 **Roguelike roulette game**: a roulette roguelike in development for a commercial release on Steam (closed source)
- ✋ **[Face + hand tracker](https://github.com/philippw23/TODO)**: <!-- TODO: repo name --> real-time face tracking, now adding hand tracking with gesture controls and occlusion handling
- 🦾 **[UR5e: IK vs. RL](https://github.com/philippw23/robot_arm-rl_vs_ik)**: extending the benchmark (see the featured table below)
- 🤖 **More RL experiments**: small game environments and agents

**Next up:** 🚗 a project on [nuScenes](https://www.nuscenes.org/), the autonomous-driving dataset <!-- TODO: task, e.g. 3D detection / tracking / prediction -->

## Tech

**ML / RL:** PyTorch · Gymnasium · SAC / DQN · Hugging Face (diffusers, LoRA) · StyleGAN2-ADA · W&B
**Robotics / Sim:** MuJoCo · kinematics & control
**Vision / AR:** OpenCV · Godot 4 · C++ (GDExtension)
**Tooling:** Python · C++ · Git · SLURM

## Contact

✉️ [philipp.wiese23@gmail.com](mailto:philipp.wiese23@gmail.com) · [LinkedIn](https://www.linkedin.com/in/TODO) <!-- TODO: LinkedIn URL -->
