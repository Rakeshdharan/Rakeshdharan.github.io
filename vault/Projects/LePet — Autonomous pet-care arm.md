---
title: LePet — Dual-function autonomous pet-care arm
status: published
featured: true
order: 2
year: 2026
context: 1st Place (Hugging Face Track) · HackLab Robotics Berlin 2026 · Team LePet
domains: [Robot learning, Manipulation, Perception]
stack: [SmolVLA, LeRobot, Python, OpenCV, AprilTags, PyBullet, Feetech servos]
plain: Built a dual-function robot arm that won 1st place in the Hugging Face track in Berlin. One mode sorts treats and pills into moving cups; the second watches with two cameras and safely shoos a curious cat away from food on the table.
technical: Dual-module autonomous robotic arm for dynamic pet-care scenarios built by Team LePet (1st Place, Hugging Face Track, 1st Edition AI × Robotics Hackathon at CIC Berlin). Combines AprilTag-calibrated vision + IK sorting with a multimodal reactive SmolVLA policy.
outcome: Won 1st Place in the Hugging Face track at HackLab Robotics Berlin; both modules executed cleanly in live final demonstrations.
repo: Rakeshdharan/SO101
video:
---

## The problem
Dynamic household pet-care involves two very different robotic skills over a single weekend build: precise pick-and-place into moving targets (treats and medication) and safe, reactive intervention when a pet approaches forbidden food on a table.

## Module 1 — Autonomous Treat Sorting
- Built an Inverse Kinematics controller paired with a real-time computer vision pipeline.
- Used **AprilTags** for spatial workspace referencing alongside real-time object classification to identify specific treats and pills and sort them into dynamically located cups.

## Module 2 — Multimodal Deterrent System
- Deployed a reactive Vision-Language-Action policy powered by **SmolVLA** to keep a cat away from food on a table.
- Fed the model four synchronized modalities: a wrist-camera video stream, a frontal-camera feed, real-time servo motor joint angles, and natural language action commands.
- Enabled the arm to detect the approaching cat and execute a safe, automated shooing motion.

## Result
- **1st Place — Hugging Face Track** at the 1st edition of the AI × Robotics Hackathon hosted by HackLab Robotics at CIC Berlin (Team LePet: Rakesh Dhamodharan, Henrique Krastev, Samuel Gustafsson, Kenan Bolik).
- Both policies ran end-to-end without failures in the final live demonstrations.
