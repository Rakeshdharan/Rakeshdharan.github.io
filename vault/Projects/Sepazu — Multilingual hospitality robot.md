---
title: Sepazu — Safe public-space hospitality robot
status: published
featured: false
order: 6
year: 2026
context: Leukerbad Robotics Hackathon · Switzerland · Team Sepazu
domains: [Software, Control]
stack: [ClawMetry, Quadruped robotics, Policy safety gating, Multilingual voice/NLP, Python]
plain: Visitors stopped for our robot dog outside a Swiss thermal spa. We built Sepazu to welcome guests in 10+ languages and guide them inside — with strict safety rules so it stays clear of pool decks, saunas, and stands completely still when children are nearby.
technical: Deployed a multilingual (10+ languages) quadruped hospitality prototype at the Leukerbad Robotics Hackathon, integrating ClawMetry runtime policy checks to surface breaches, audit requested vs. executed commands, geofence off-limit zones, and enforce standing-only mode near children.
outcome: Built and deployed a live public-space prototype for My Leukerbad with runtime safety policy enforcement and command auditing via ClawMetry.
repo:
video:
---

## The problem
Passers-by stopped for a robot dog, and staff at the Leukerbad thermal spa wanted a way to turn that curiosity into year-round guest engagement—welcoming visitors outside, answering spa questions in multiple languages, and guiding them inside. Deploying a quadruped in a busy public space with wet pool decks, hot saunas, and children requires enforceable runtime safety boundaries.

## The approach
- Worked closely with venue staff to design a guest-facing interaction flow supporting **10+ languages** for welcoming visitors, answering spa questions, and guiding guests toward the entrance.
- Built for broader public-space applicability beyond thermal spas (visitor centers, bus stops, city discovery, and hiking information).

## Safety boundaries with ClawMetry
Integrated **ClawMetry** as a runtime policy and audit layer around robot commands:
- **Policy verification & auditability:** Checks commands against venue rules, surfaces policy breaches, and logs what the robot was asked to do versus what it actually did.
- **Restricted zones:** Pool decks and hot saunas marked strictly off limits.
- **Child-proximity safety mode:** When children are nearby, prototype policy restricts the robot to **standing only**, halting locomotion and limb gestures.

## Team
Built by **Team Sepazu** (Rakesh Dhamodharan, Vivek Chand, Vivek Sai, Sahil Sanjay Rajpurkar, Om Prakash Sahu, Saman Gharagozlou, Aravind Suresh, Eaby Kollonoor Babu, and Sai) at the Leukerbad Robotics Hackathon (EIII, HerCode, EPFL AI Center, EuroTech Federation, TUM-XR, My Leukerbad).
