---
title: Learning methods on SO-101
status: published
featured: true
order: 3
year: 2026
context: Team project (3 engineers) · SO-101 arm won at HackLab Robotics Berlin
domains: [Robot learning, Manipulation]
stack: [LeRobot, X-VLA, ACT, SmolVLA, VLA-JEPA, PyTorch, Python]
plain: Trained five different robot-learning models on the exact same 10 human demonstrations and tested each one on a real desktop robot arm picking up a marker and placing it in a bowl in unseen positions.
technical: Controlled cross-policy benchmark (X-VLA, ACT, SmolVLA, VLA-JEPA, Multitask DiT) trained on a single 10-demo teleoperated dataset with Hugging Face LeRobot and evaluated out-of-distribution on real SO-101 hardware (won at HackLab Robotics Berlin).
outcome: Real-hardware OOD pick-and-place success rates (directional, 2–4 trials/model): X-VLA 100% (4/4), ACT 87.5%, SmolVLA 75%, VLA-JEPA 62.5%, Multitask DiT 0% (0/2).
repo: Rakeshdharan/learning-methods-so101
image: https://raw.githubusercontent.com/Rakeshdharan/learning-methods-so101/main/docs/media/xvla-1.gif
links:
  - Dataset on Hugging Face | https://huggingface.co/datasets/Rakeshdharan56/pick_place_marker_bowl
  - X-VLA checkpoint | https://huggingface.co/Rakeshdharan56/xvla-pick-place-marker-bowl
  - VLA-JEPA checkpoint | https://huggingface.co/Rakeshdharan56/vla-jepa-pick-place-marker-bowl
---

## The problem
Robot-learning papers rarely compare policies on the exact same tiny dataset and physical arm. Together with Sahil Sanjay Rajpurkar and Vivek Sai on the SO-101 arm we won at HackLab Robotics Berlin ([[LePet — Autonomous pet-care arm]]), we tested whether a robot can learn a new task from just 10 human demonstrations.

## The approach
- Collected 10 teleoperated demonstrations of picking up a marker and placing it in a bowl on the SO-101 arm using Hugging Face LeRobot.
- Trained five architectures (`X-VLA`, `ACT`, `SmolVLA`, `VLA-JEPA`, `Multitask DiT`) on that single dataset.
- Evaluated every policy on physical SO-101 hardware with the marker and bowl placed in positions unseen during training.

## Results

| Policy | Params | Training | Trials | Success rate |
|---|---|---|---|---|
| **X-VLA** (soft-prompt fine-tune) | ~879M | 5,000 steps | 4 | **100%** (4/4) |
| **ACT** (from scratch) | ~52M | 20,000 steps | 4 | 87.5% |
| **SmolVLA** (fine-tune) | ~450M | 20,000 steps | 4 | 75% |
| **VLA-JEPA** (Qwen3-VL-2B + V-JEPA2) | ~2.77B | 20,000 steps | 4 | 62.5% |
| **Multitask DiT** (CLIP + DiT head) | ~450M | 4,550 steps | 2 | 0% (0/2) |

## Key findings
- **X-VLA won in 1/4 the training steps:** X-VLA achieved 4/4 (100%) despite training for only 5,000 steps compared with 20,000 steps for the other policies.
- **Small from-scratch models remain competitive:** ACT (~52M parameters, trained from zero) scored 87.5%, performing nearly on par with much larger pre-trained VLAs.
- **Failure modes matter:** VLA-JEPA (62.5%) grasped the marker reliably but was too slow to release it cleanly over the bowl.
- **Caveat & open source:** With 2–4 trials per model, these numbers show direction rather than statistical finality. Code, trained Hugging Face checkpoints, the 10-demo dataset, and full decision/mistake logs are open source; next steps explore cross-lab demonstration transfer and synthetic data augmentation.
