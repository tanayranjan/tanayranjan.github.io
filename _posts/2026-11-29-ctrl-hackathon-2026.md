---
lng_pair: id_ctrl_hackathon_2026
title: "From VR Teleoperation to Imitation Learning: CTRL Hackathon 2026"
author: Tanay Ranjan
img: ":ctrl-hackathon-2026/team-with-unitree-g1.jpg"
category: Projects
tags: [Robotics, Hackathon, Humanoids, Teleoperation, Imitation Learning, Manipulation]
date: 2026-11-29 12:00:00 +0100
permalink: /posts/2026-11-29-ctrl-hackathon-2026
meta_description: "Using VR teleoperation and imitation learning to seat wall insulation with a Unitree G1 at the CTRL Hackathon in Aachen."
---

**27–29 November 2026 \| Aachen, Germany**

Just a month after participating in the robo.innovate Hackathon in Munich, I reunited with my teammates from Kalman Krew for another robotics challenge. This time, however, we were moving from industrial robotic arms to humanoid robots, and from conventional manipulation pipelines to learning-based robotic manipulation.

The Construction Robotics Hackathon 2026, organized by the Construction Technology and Robotics Laboratory (CTRL) in Aachen, brought together participants from robotics, computer science, engineering and construction to tackle real-world industrial challenges over 48 hours.

Our team consisted of [Varun Teja Kondra](https://www.linkedin.com/in/varun-teja-988359142/), [Shiva Rudra Lolla](https://lshivarudra.github.io/), [Ameed Nazhurudeen Sheikh Ali](https://www.linkedin.com/in/ameed-robotics/) and myself.

<figure style="max-width: 480px; margin: 1.5em auto;">
  <img src="{{ '/assets/img/posts/ctrl-hackathon-2026/team-with-unitree-g1.jpg' | relative_url }}" alt="Our four team members posing with the Unitree G1 behind the timber frame filled with insulation." width="1067" height="1600" loading="eager" decoding="async" style="display: block; width: 100%; height: auto;">
  <figcaption>Kalman Krew with the Unitree G1 and our timber-frame insulation setup at CTRL.</figcaption>
</figure>

## The Challenge: Insulate the Wall

Our challenge, supported by Bien-Zenker and Hanse Haus, focused on automating the insulation of prefabricated timber-frame walls using a Unitree G1 EDU humanoid robot.

The objective was to pick up a rectangular piece of insulation material, known as a *batt*, and insert it into a corresponding cavity in the timber frame, known as a *bay*.

The complete task involved:

1. Locating the stack of insulation batts.
2. Navigating towards the stack.
3. Picking up an individual batt using both arms.
4. Transporting it to the timber frame.
5. Aligning and inserting it into the bay.
6. Ensuring that the insulation was properly seated without significant gaps.

Although this might initially appear to be a straightforward pick-and-place task, the deformable nature of the insulation makes it considerably more challenging.

Unlike rigid objects, insulation can bend, compress and change shape during manipulation. Its edges can also get caught against the timber frame, requiring coordinated interaction between both arms to achieve proper placement.

<figure style="max-width: 480px; margin: 1.5em auto;">
  <img src="{{ '/assets/img/posts/ctrl-hackathon-2026/unitree-g1-insulation-setup.jpg' | relative_url }}" alt="A teammate holding a controller beside the Unitree G1, with a large insulation batt in the foreground." width="1067" height="1600" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
  <figcaption>The G1 beside the insulation material: a close look at the scale of the batt relative to the robot's arms and hands.</figcaption>
</figure>

## Day 1: Deciding on Our Approach

I arrived at the CTRL Lab on Friday evening, around 5 PM, while the rest of my team joined approximately two hours later following a delayed train from Bonn.

After the introductory sessions and challenge briefings, we began discussing possible approaches to the problem.

We decided to explore **imitation learning**, where a robot learns to perform a task from human demonstrations rather than relying entirely on manually programmed motion sequences.

For this purpose, we were provided with a Meta Quest 3 VR headset, which would allow us to teleoperate the humanoid robot and collect demonstrations directly on the physical hardware.

Our intended pipeline was:

**VR teleoperation → Demonstration collection → Policy training → Autonomous execution → Quality assessment**

However, before we could begin collecting demonstrations, we encountered our first major challenge: getting teleoperation to work.

## Day 2: Bringing the Humanoid Under VR Control

A significant part of my work during the hackathon involved establishing communication between the Meta Quest 3, our computer and the Unitree G1.

After troubleshooting the network configuration and teleoperation setup, I was able to establish a working connection on the second day.

Using the VR controllers, we could command the robot's arm movements and interact with the insulation material through its hands.

Seeing a humanoid robot respond to human movements through a VR interface was one of the most interesting moments of the hackathon for me.

<figure style="margin: 1.5em 0;">
  <div style="display: flex; flex-wrap: wrap; gap: 1em; justify-content: center;">
    <div style="flex: 1 1 220px; max-width: 360px;">
      <img src="{{ '/assets/img/posts/ctrl-hackathon-2026/vr-teleoperation-setup.jpg' | relative_url }}" alt="Two teammates working with the Meta Quest headset, controllers and a laptop." width="1067" height="1600" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
    </div>
    <div style="flex: 1 1 220px; max-width: 360px;">
      <img src="{{ '/assets/img/posts/ctrl-hackathon-2026/unitree-g1-vr-control.jpg' | relative_url }}" alt="The Unitree G1 with both arms extended and a seated teammate wearing the VR headset behind it." width="1067" height="1600" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
    </div>
  </div>
  <figcaption>Working on the VR interface together and teleoperating the G1's arms using the Meta Quest headset and controllers.</figcaption>
</figure>

However, controlling the robot's locomotion proved considerably more challenging. Although upper-body teleoperation was functional, we were unable to achieve sufficiently reliable forward, backward and lateral movement.

Given the limited time available, we decided to narrow the scope of our project and focus on one of the most important stages of the original challenge: seating the insulation batt inside the timber-frame cavity.

## Collecting Real-World Demonstrations

Instead of attempting the complete autonomous pickup and transportation sequence, we manually positioned the insulation batt on or near the timber frame.

We then used VR teleoperation to demonstrate how the robot could slide, align and press the material into the cavity using its palms.

<figure style="max-width: 480px; margin: 1.5em auto;">
  <img src="{{ '/assets/img/posts/ctrl-hackathon-2026/assisted-insulation-handling.jpg' | relative_url }}" alt="The VR-operated G1 reaching towards an upright insulation batt while I hold it steady beside the timber frame." width="1067" height="1600" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
  <figcaption>Exploring insulation handling under VR control, while I support the batt beside the timber frame.</figcaption>
</figure>

We recorded demonstrations for two scenarios:

- **Scenario 1 — Pressing:** Eight episodes in which the batt was already positioned above the bay but was not properly seated. The robot had to press it down into the cavity.
- **Scenario 2 — Pulling and pressing:** One episode in which the batt was positioned near the edge of the frame. The robot first had to pull it towards the cavity before pressing it down.

The eight pressing demonstrations contained approximately 13,708 frames.

Our recording pipeline paired visual observations from the robot's head camera with measured robot joint positions and commanded actions. The arm and hand representation consisted of 26 joint channels, with a target recording frequency of 30 Hz.

These demonstrations formed the basis for training a learning-based manipulation policy.

## Training an ACT Policy

For imitation learning, we used **Action Chunking with Transformers (ACT)** through Hugging Face's LeRobot framework.

ACT is an imitation learning approach introduced by Zhao et al. in their 2023 paper, *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware*.

Rather than predicting an individual robot action at each time step, ACT predicts a sequence of future actions, referred to as an action chunk. This makes it particularly interesting for tasks requiring coordinated and temporally consistent manipulation.

In our case, the policy learned from camera observations and robot joint positions, using the demonstrator's commanded joint positions as training targets.

Our reported training configuration was:

| Parameter | Value |
|---|---|
| Model | ACT |
| Framework | LeRobot |
| Model parameters | ~52 million |
| Training steps | 20,000 |
| Batch size | 64 |
| Training GPU | NVIDIA A40 |
| Training duration | ~2.5 hours |

After training, we attempted to deploy the learned policy directly on the Unitree G1.

The robot exhibited reaching, sweeping and pressing-like movements resembling parts of the recorded demonstrations. However, the motions were inconsistent, and the policy did not yet demonstrate reliable task completion.

Unfortunately, the limited time remaining prevented us from collecting additional demonstrations, refining the model and conducting systematic hardware validation.

Nevertheless, we had progressed from an initially non-functional teleoperation setup to real-world demonstration collection, policy training and an initial autonomous rollout within a single weekend.

## Assessing the Quality of Insulation Placement

An important aspect of the original challenge was not simply placing the batt into the cavity, but also determining whether it had been inserted correctly.

Our proposed approach involved using an external RGB-D camera to evaluate three geometric metrics:

| Metric | Target |
|---|---|
| Cavity coverage | At least 95% |
| Maximum edge gap | No greater than 10 mm |
| Mean flushness error | Within ±15 mm |

The idea was to identify areas where the insulation was not properly seated and use this information to guide further corrective manipulation.

This would form a closed-loop system in which the robot could perform an initial placement, assess its quality, correct problematic regions and evaluate the result again.

Although the quality-assessment software was developed, integrating and validating this feedback loop with the learned manipulation policy remained future work.

## What I Learned

This hackathon was particularly valuable because it exposed me to a different side of robotics.

My previous robotics experience has primarily involved classical control, autonomous navigation and robotic manipulation. Working with a humanoid robot and exploring imitation learning gave me a practical introduction to how human demonstrations can be translated into learned robot policies.

It also highlighted several important challenges:

- The importance of reliable teleoperation and data collection infrastructure.
- The difficulties of coordinating locomotion and upper-body manipulation on humanoid robots.
- The complexity of manipulating deformable materials.
- The importance of diverse, high-quality demonstrations for imitation learning.
- The gap between training a policy and achieving reliable performance on physical hardware.

This experience further sparked my curiosity about humanoid teleoperation, imitation learning and the integration of learning-based robot policies with traditional control methods.

<figure style="margin: 1.5em 0;">
  <img src="{{ '/assets/img/posts/ctrl-hackathon-2026/team-discussion.jpg' | relative_url }}" alt="Our team presenting our work beside an upright timber-frame panel during the final presentation at CTRL." width="1600" height="1067" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
  <figcaption>Presenting our work during the final presentation at the CTRL Hackathon.</figcaption>
</figure>

## Future Directions

Given more time and access to the robot, I would be interested in exploring:

- More reliable whole-body teleoperation.
- Larger and more diverse demonstration datasets.
- Learning complete bimanual pickup and placement sequences.
- Systematic evaluation of the ACT policy on physical hardware.
- Integration of depth-based quality assessment with corrective manipulation.
- Combining learned manipulation policies with classical feedback control.

## Acknowledgments

A big thank you to my teammates, Varun, Shiva and Ameed, for another memorable robotics hackathon together.

I would also like to thank the Construction Technology and Robotics Laboratory (CTRL), Bien-Zenker, Hanse Haus and everyone involved in organizing and supporting the event for providing us with the opportunity to work on a real-world construction robotics problem using a humanoid robot.

<figure style="margin: 1.5em 0;">
  <img src="{{ '/assets/img/posts/ctrl-hackathon-2026/hackathon-group.jpg' | relative_url }}" alt="A large group gathered for a cheerful photo beneath the CTRL sign in the lab." width="1600" height="1067" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
  <figcaption>A group photo with the CTRL Hackathon community in Aachen.</figcaption>
</figure>

I look forward to further exploring this direction in robotics!

## References

- [Construction Robotics Hackathon 2026](https://www.ctrl-rwth.de/events/ctrl-hackathon-2026)
- [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware — Zhao et al., 2023](https://arxiv.org/abs/2304.13705)
- [Hugging Face LeRobot — ACT](https://huggingface.co/docs/lerobot/main/en/act)
- [CTRL Hackathon 2026 Starter Kit](https://github.com/smarobix/ctrl-hackathon-2026-kit)
