---
lng_pair: id_di_monta_hackathon_2026
title: "Teaching a Robot to Open a Recycling Machine: Our di.monta Hackathon Story"
author: Tanay Ranjan
img: ":di-monta-hackathon-2026/prototype-development.jpg"
category: Projects
tags: [Robotics, Hackathon, Reinforcement Learning, Computer Vision, Manipulation, MuJoCo]
date: 2026-12-15 12:00:00 +0100
permalink: /posts/2026-12-15-di-monta-hackathon-2026
meta_description: "Our TOMRA T9 disassembly project at di.monta Hackathon 2026: robot learning, RGB-D perception, simulation results, and close-range depth challenges."
---

<!-- outline-start -->
Learning, perception and close-range depth: what we built, what worked in simulation, and why autonomous TOMRA T9 disassembly remained unfinished.
<!-- outline-end -->

At the di.monta Hackathon 2026, our team set out to automate part of the disassembly of a TOMRA T9 reverse vending machine—the kind of machine that takes back empty bottles for recycling. Our robot was a Universal Robots UR20 equipped with an OnRobot 2FG7 gripper and a wrist-mounted RealSense D455 camera.

Our team consisted of [Smit Vadera](https://www.linkedin.com/in/smit-vadera-25a928248/), [Abhinav Vattumilli](https://www.linkedin.com/in/abhinav-vattumilli/), [Vaishnava Hari](https://www.linkedin.com/in/vaishnavahari/) and myself.

The goal sounded manageable: open the machine, undo a fastener, and remove the PCB module. In practice, each of those steps contained a different robotics problem. The door was self-closing, the PCB module was awkward to grasp, and the machine could change position between test runs. A sequence of fixed robot waypoints would only solve one arrangement of the cell.

We explored two main software approaches: robot learning in simulation, followed by perception and model-based manipulation. Neither became a complete autonomous hardware solution before the deadline. We did, however, build useful pieces, obtain simulation results, and learn where our assumptions broke down.

<figure style="margin: 1.5em 0;">
  <img src="{{ '/assets/img/posts/di-monta-hackathon-2026/prototype-development.jpg' | relative_url }}" alt="Two hackathon participants holding the magnetic door stopper and a lifting-harness prototype." width="4096" height="2304" loading="eager" decoding="async" style="display: block; width: 100%; height: auto;">
  <figcaption>Prototype development during di.monta: the magnetic door stopper and an aluminium-frame PCB lifting harness.</figcaption>
</figure>

## The task was more than opening a door

Our intended workflow had four stages: release the latch, open and hold the door, unscrew the retaining fastener, and lift out the PCB module.

The mechanical work mattered as much as the software. We iterated on custom gripper fingers to hold the tool and harness, considered a floor wedge before selecting a magnetic door-stopper concept, and developed a harness for lifting the large PCB module. The finger designs went through fit problems and a collision failure; the later version added ribs and a more suitable grasp pocket. The harness evolved toward an aluminium-supported structure with adjustable brackets to accommodate measurement error.

These designs addressed access, holding and extraction. They also made the software problem more realistic: the robot needed to account for the actual shape of its fingers and the space around the moving door.

<figure style="margin: 1.5em auto; max-width: 820px;">
  <div style="display: flex; flex-wrap: wrap; gap: 1em; justify-content: center;">
    <div style="flex: 1 1 240px; min-width: 0; max-width: 390px;">
      <img src="{{ '/assets/img/posts/di-monta-hackathon-2026/magnetic-door-stopper.jpg' | relative_url }}" alt="Magnetic door-stopper prototype with its magnet, switch wiring and controller." width="2304" height="4096" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
    </div>
    <div style="flex: 1 1 240px; min-width: 0; max-width: 390px;">
      <img src="{{ '/assets/img/posts/di-monta-hackathon-2026/pcb-lifting-harness.jpg' | relative_url }}" alt="Aluminium-frame PCB lifting-harness prototype with printed supports and a handle." width="2304" height="4096" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
    </div>
  </div>
  <figcaption>The physical prototypes: magnetic door stopper (left) and aluminium-frame PCB lifting harness (right). The harness was built for the planned extraction stage; autonomous extraction remained unfinished.</figcaption>
</figure>

<figure style="margin: 1.5em 0;">
  <img src="{{ '/assets/img/posts/di-monta-hackathon-2026/gripper-iterations.png' | relative_url }}" alt="Gripper-finger design iterations from the team presentation" width="1600" height="900" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
  <figcaption>The mechanical iterations documented in our presentation. Tooling development was part of the project even though the full autonomous extraction workflow remained unfinished.</figcaption>
</figure>

## First approach: learn the latch interaction in simulation

Our initial plan was to use robot learning. We built a MuJoCo model of the machine, the UR20 arm and the 2FG7 gripper, then defined reinforcement-learning tasks with mjlab and RSL-RL PPO. The first task asked the arm to push the pivot latch into its unlocked position. A second task extended the idea to grasping the handle and opening the door.

<figure style="margin: 1.5em 0;">
  <img src="{{ '/assets/img/posts/di-monta-hackathon-2026/workcell.png' | relative_url }}" alt="The modeled workcell with the machine door open" width="1200" height="900" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
  <figcaption>Our MuJoCo workcell model. This image shows simulation geometry, not an autonomous hardware run.</figcaption>
</figure>

There was a useful simplification: the simulated task knew where the latch was. More precisely, the policy received target vectors and mechanism state derived from simulator sites and joints. The target geometry was configured in the scene rather than detected from camera images. That let us investigate how the robot might approach and interact with the mechanism before solving visual localization.

We made more progress here than simply moving toward the latch. The saved training journal records policies that reached and unlocked it. But the way they did it exposed the gap between a numerical success condition and a usable manipulation skill.

One run learned to unlock the latch by hitting it. Moving the reset position back to the robot's home pose created another problem: a narrowly shaped reaching reward offered almost no useful signal when the tool started about 1.3 metres away. An orientation reward could also pay the policy for remaining far from the target. Later changes added a broader reaching reward, proximity-dependent alignment and relative joint actions.

Then we encountered the contact trade-off. Strong impact penalties discouraged the policy from pushing; weaker penalties allowed unlocking, but still rewarded an aggressive interaction. The journal's replay of one checkpoint reported 256 unlocks in 256 episodes, alongside a median peak finger force of approximately **4.4 kN in simulation**. Those force values depend on the simulated contact model, but they clearly did not support transferring that policy to the real machine.

Our learning approach therefore produced a partial simulation result, not a finished hardware skill. We had neither a validated gentle policy nor a trained complete door-opening workflow by the deadline. Time for further training, integration and validation ran out.

The surviving local projects contain the task definitions and training journal, but no RL checkpoint or RL-policy video. The simulation video linked below belongs to the later perception and model-based approach.

## Second approach: locate the machine, find the latch, plan the motion

We then focused on a more explicit pipeline. Instead of asking one policy to solve the whole interaction, we separated machine registration, latch detection, coordinate transforms and staged motion.

The later registration method used depth observations of the machine's two front support rods. Their positions and known spacing provided an estimate of the machine's horizontal position and yaw. Roll, pitch and floor height remained assumptions. Earlier code also explored door-plane fitting and marker-based localization; the support-rod method became the later pipeline described in our presentation.

At a separate latch view, a Python detector matched grayscale appearance and edge templates. It rejected weak or ambiguous matches and estimated image points associated with the latch pivot and contact location. Camera intrinsics, hand-eye calibration and registered geometry were then used to map those observations into robot-frame targets.

This made the dependencies visible. A convincing rectangle in an image was only the beginning: moving a fingertip to the mechanism required trustworthy calibration, target geometry and contact offsets.

<figure style="margin: 1.5em 0;">
  <img src="{{ '/assets/img/posts/di-monta-hackathon-2026/architecture.png' | relative_url }}" alt="MuJoCo and Isaac simulation architecture" width="1280" height="720" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
  <figcaption>MuJoCo handled physics. Isaac supplied rendered camera observations. Python performed perception and staged control.</figcaption>
</figure>

We used MuJoCo for robot and mechanism dynamics, and an Isaac Sim bridge for RGB-D imaging. The bridge mirrored scene geometry and poses into the renderer; Python processed the returned observations. Isaac was the image source, rather than the latch detector itself.

We also tested the image detector on recorded hardware images. In two held-out recordings, the updated model accepted **6 of 9 fully visible frames**, produced **0 false accepts on 61 frames labelled absent**, and accepted **0 of 6 partial views**. That was a useful small check, but three fully visible cases were still missed. The evaluation measured image acceptance, not independent 3D contact-point accuracy or manipulation success.

<figure style="margin: 1.5em 0;">
  <img src="{{ '/assets/img/posts/di-monta-hackathon-2026/real-detections.png' | relative_url }}" alt="Accepted latch detections in held-out recorded images" width="1680" height="420" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
  <figcaption>The six accepted held-out detections. This image demonstrates image localization; it does not establish that the real robot could make accurate contact.</figcaption>
</figure>

## What the simulation video actually shows

<figure style="margin: 1.5em 0;">
  <video controls playsinline preload="metadata" poster="{{ '/assets/img/posts/di-monta-hackathon-2026/latch-contact.png' | relative_url }}" aria-label="Latch release in simulation" style="display: block; width: 100%; height: auto; background: #101820;">
    <source src="{{ '/assets/videos/posts/di-monta-hackathon-2026/latch-simulation.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video. <a href="{{ '/assets/videos/posts/di-monta-hackathon-2026/latch-simulation.mp4' | relative_url }}">Download the video</a>.
  </video>
  <figcaption>36-second silent simulation replay. Saved Isaac observations introduce approach, contact, push and withdrawal in MuJoCo; this is not an RL-policy video.</figcaption>
</figure>

The clip begins with saved Isaac observations of machine alignment and latch detection. It then shows a MuJoCo dynamics replay of the saved approach, contact, push and withdrawal targets, including operator corrections. The wrist image displayed during the motion is a frozen precontact capture, labelled that way in the video.

The replay's diagnostics report about **32.36° of latch rotation**, crossing an **assumed 25° release threshold**, followed by about **10.60° of passive door opening**. Peak simulated latch contact force was **9.34 N**, with no unplanned contact reported by the replay's guards. These results belong to a different controller and mechanism configuration from the earlier RL experiments; they are not evidence that the learned policy's impact problem was solved.

A [separate post-latch door replay]({{ '/assets/videos/posts/di-monta-hackathon-2026/door-opening-simulation.mp4' | relative_url }}) reached about **70.50°** of opening. It started after latch release, so the two clips do not establish an uninterrupted camera-to-latch-to-door autonomous run. Their angles and forces are simulator diagnostics, and the controller did not independently verify the final door angle through perception.

<figure style="margin: 1.5em 0;">
  <video controls playsinline preload="metadata" poster="{{ '/assets/img/posts/di-monta-hackathon-2026/workcell.png' | relative_url }}" aria-label="Separate post-latch door-opening replay" style="display: block; width: 100%; height: auto; background: #101820;">
    <source src="{{ '/assets/videos/posts/di-monta-hackathon-2026/door-opening-simulation.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video. <a href="{{ '/assets/videos/posts/di-monta-hackathon-2026/door-opening-simulation.mp4' | relative_url }}">Download the video</a>.
  </video>
  <figcaption>24-second silent MuJoCo replay from a saved post-latch state. This is separate from the latch replay and has no independent final visual verification.</figcaption>
</figure>

<figure style="margin: 1.5em 0;">
  <img src="{{ '/assets/img/posts/di-monta-hackathon-2026/latch-contact.png' | relative_url }}" alt="Simulated approach to the latch" width="1920" height="1080" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
  <figcaption>A close-up from the latch replay. The visual progress was encouraging, while the evidence remained limited to the simulated experiment.</figcaption>
</figure>

## Where the perception approach ran into hardware

The key perception blocker on the real setup was close-range depth.

As the wrist camera approached the latch, RGB could still show the target while stereo depth became invalid. That broke the assumption that a visible target would also provide the metric information needed for contact localization. The failure happened at exactly the stage where we needed accurate geometry most.

It would be misleading to describe this as a universal rule that a D455 cannot work below one fixed distance. Minimum depth distance depends on stream configuration. The manufacturer's D400 datasheet, for example, lists different minimum-Z values for the D455 family at different resolutions: 520 mm at 1280×720 and 320 mm at 640×480. These are specification examples, not measurements of our particular camera settings. [RealSense D400 datasheet, Table 4-11](https://www.realsenseai.com/wp-content/uploads/2024/10/Intel-RealSense-D400-Series-Datasheet-October-2024.pdf#page=89).

For our pipeline, the practical result was that the observation geometry did not reliably support the close-contact step. We needed to validate a useful camera standoff and the transforms from that observation to the fingertip. The code also explored intersecting an RGB ray with a registered plane, but that depends on a good plane estimate and calibration; it cannot recover arbitrary missing geometry.

Close-range depth loss was a major blocker, alongside unfinished calibration and contact integration. We did not have enough time to finish and validate those pieces on the physical cell.

## Recording the unscrewing demonstrations

Alongside the perception and simulation work, I recorded demonstrations for the nut-unscrewing task by operating the UR20 through its teach pendant. These were manually guided hardware demonstrations, distinct from the autonomous pipeline we were trying to build.

<figure style="margin: 1.5em auto; max-width: 820px;">
  <div style="display: flex; flex-wrap: wrap; gap: 1em; justify-content: center;">
    <div style="flex: 1 1 240px; min-width: 0; max-width: 390px;">
      <img src="{{ '/assets/img/posts/di-monta-hackathon-2026/teach-pendant-unscrewing-overview.jpg' | relative_url }}" alt="Tanay operating the teach pendant beside the UR20 and open TOMRA machine while recording unscrewing demonstrations." width="1864" height="4096" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
    </div>
    <div style="flex: 1 1 240px; min-width: 0; max-width: 390px;">
      <img src="{{ '/assets/img/posts/di-monta-hackathon-2026/teach-pendant-unscrewing-closeup.jpg' | relative_url }}" alt="Closer view of Tanay using the teach pendant while observing the robot at the open machine." width="1864" height="4096" loading="lazy" decoding="async" style="display: block; width: 100%; height: auto;">
    </div>
  </div>
  <figcaption>Recording the nut-unscrewing dataset with the UR20 teach pendant. Left: the complete robot and open machine. Right: a closer view of the manually guided demonstration setup.</figcaption>
</figure>

## What we completed—and what remained

By the end, we had a modeled workcell, state-based RL tasks and documented training experiments, a perception pipeline with a small held-out image evaluation, staged simulation replays, calibration and recording tools, and several mechanical design iterations.

We also retained [recorded physical demonstrations]({{ '/assets/videos/posts/di-monta-hackathon-2026/recorded-hardware-demonstrations.mp4' | relative_url }}) of individual latch, door and nut-turn operations. These helped us inspect motion and plan replay candidates. They were separate demonstrations rather than proof of a complete autonomous sequence, and the nut-turn recordings did not independently establish full nut removal.

<figure style="margin: 1.5em 0;">
  <video controls playsinline preload="metadata" poster="{{ '/assets/img/posts/di-monta-hackathon-2026/hardware-demonstrations-poster.png' | relative_url }}" aria-label="Recorded individual hardware task demonstrations" style="display: block; width: 100%; height: auto; background: #101820;">
    <source src="{{ '/assets/videos/posts/di-monta-hackathon-2026/recorded-hardware-demonstrations.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video. <a href="{{ '/assets/videos/posts/di-monta-hackathon-2026/recorded-hardware-demonstrations.mp4' | relative_url }}">Download the video</a>.
  </video>
  <figcaption>48-second silent collage of separate physical latch, door and nut-turn demonstrations. Sparse recorded images are held between samples; this is not a continuous autonomous disassembly run.</figcaption>
</figure>

Autonomous end-to-end hardware disassembly remained incomplete. Unscrewing and harness-assisted PCB extraction also remained unfinished as autonomous simulation stages. Motion previews for those later stages were planning aids.

## What I would change next time

I would start by testing the sensor from the poses the task actually needs. An overview image and a contact view impose different requirements. I would verify depth validity, hand-eye calibration and fingertip offsets at those poses before building the full manipulation sequence around them.

For the learning approach, I would evaluate peak contact force and behavior alongside unlock rate from the first experiments. The reward needed to guide the arm from its starting distance and make sustained, gentle interaction useful. A policy that maximizes the unlock score through impact still leaves the central manipulation problem unresolved.

For the perception approach, I would validate one short chain first: observe from a reliable standoff, estimate the latch target, approach, make contact, release, withdraw and verify the result. Only after repeating that chain would I extend it to door opening, tool use and extraction.

We did not finish the autonomous system we set out to build. The hackathon still gave us a concrete account of what worked in simulation, what survived contact with real sensing, and what the next iteration needs to establish.

---

Source code: [tomra-robotic-disassembly](https://github.com/tanayranjan/tomra-robotic-disassembly).

Project evidence: [team presentation]({{ '/assets/files/posts/di-monta-hackathon-2026/team-blue-presentation.pptx' | relative_url }}), [training journal]({{ '/assets/files/posts/di-monta-hackathon-2026/latch-training-journal.md' | relative_url }}), [perception evaluation notes]({{ '/assets/files/posts/di-monta-hackathon-2026/latch-perception-evaluation.md' | relative_url }}), [saved evaluation report]({{ '/assets/files/posts/di-monta-hackathon-2026/latch-evaluation.json' | relative_url }}), and [video provenance]({{ '/assets/files/posts/di-monta-hackathon-2026/video-provenance.json' | relative_url }}).
