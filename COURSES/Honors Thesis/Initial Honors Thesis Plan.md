## Timeline
- [ ] Dec 11th: Honors Plan (approved Honors Final Plan of Study in Quest)
- [ ] Feb 5th: Honors Scholar Thesis Plan submitted (approved in Kuali. Includes: title, project description, approvals from Thesis Supervisor and Honors Advisor)
- [ ] Feb 12th: Apply to graduate (Student Administration System) and submit Major & Minor Final Plans of Study
- [ ] Apr 30th: Final thesis due, approved by Thesis Supervisor and Honors Advisor in Quest
- [ ] Apr 30th: Honors Senior Survey
## Thesis Options
### Foundation Model
- Training a new foundation model is not possible. They require enormous amounts of data (often hundreds of thousands to millions of episodes) and often need tens to hundreds of high-end GPUs to train.
- Fine tuning an existing model is an option. These models are already trained on large datasets, and some are designed to adapt to a new robot with a small amount of data (roughly an hour of driving the robot by hand and recording camera images and movement).
	- Something new would have to be added to this because this is not necessarily new work

| Model | Type | Year | Paper | Venue | Size | Input → Output | Notes for this project |
| --- | --- | --- | --- | --- | --- | --- | --- |
| GNM | Image-goal nav | 2022 | [arXiv 2210.03370](https://arxiv.org/abs/2210.03370) | ICRA 2023 | ~9M* | RGB + goal image → waypoints | First of the Berkeley line; trained on 60 hrs from 6 robots. Superseded by ViNT/NoMaD. |
| ViNT | Image-goal nav | 2023 | [arXiv 2306.14846](https://arxiv.org/abs/2306.14846) | CoRL 2023 | 31M | RGB + goal image → waypoints + distance to goal | Built for fine tuning (~1 hr of data for a new robot/environment); goal can be swapped for other inputs (e.g. GPS, directions) via a small adapter. Deployed on a quadruped in the paper. |
| NoMaD | Image-goal nav + exploration | 2023 | [arXiv 2310.07896](https://arxiv.org/abs/2310.07896) | ICRA 2024 | 19M | RGB (+ optional goal image) → waypoints | Diffusion policy; works with or without a goal, so it can also explore. Smallest and easiest to run in real time. |
| NaVid | Language nav (VLM) | 2024 | [arXiv 2402.15852](https://arxiv.org/abs/2402.15852) | RSS 2024 | ~7B* | RGB video + text instruction → next step | RGB only (no depth/map). Needs a GPU off-board. |
| LeLaN | Language-conditioned nav | 2024 | [arXiv 2410.03603](https://arxiv.org/abs/2410.03603) | CoRL 2024 | Small* | RGB + object description → actions | Goes to objects named in language ("go to the chair"); trained on 130+ hrs of in-the-wild video. Lightest language option. |
| NaVILA | Language nav (VLA) for legged robots | 2024 | [arXiv 2412.04453](https://arxiv.org/abs/2412.04453) | RSS 2025* | ~8B* | RGB + text instruction → mid-level moves ("move forward 75 cm") | Shown on a Go2. Needs a separate walking controller (the Go2's built-in one could fill this role). GPU off-board. |
| Uni-NaVid | Language nav (VLA), multi-task | 2024 | [arXiv 2412.06224](https://arxiv.org/abs/2412.06224) | RSS 2025* | ~7B* | RGB video + text instruction → actions | Combines several nav tasks (instruction following, object search, following a person) in one model; trained on 3.6M samples. GPU off-board. |
| Dual-Anchoring | Language nav (Video-LLM) | 2026 | [arXiv 2604.17473](https://arxiv.org/abs/2604.17473) | ECCV 2026 | ~7B* (built on StreamVLN / LLaVA-Video) | RGB video + text instruction → discrete actions (forward, left, right, stop) | Fixes "state drift" (losing track of how much of the instruction is done). Deployed on a **Go2**, RGB only, with inference on a remote GPU server: the same setup we'd need for the Pro. Trained only in simulation, no real-world fine tuning. Code promised but not released yet. |
| From Routes to Steps | Language nav (two VLMs) | 2026 | [arXiv 2608.03143](https://arxiv.org/abs/2608.03143) | Not stated | 2 × 3B (Qwen2.5-VL-3B) | RGB + route instruction → current sub-instruction + short action chunks | One model tracks which step of the instruction the robot is on (and notices when it's off track); the other picks the next moves. Deployed on a **Go2** with a single RGB camera and a workstation GPU. Code not stated; [project page](https://sisyphus-hxy.github.io/Route2Step/). |

\* Not yet confirmed from the paper (from memory). ViNT and NoMaD sizes and all titles/dates/arXiv links were checked against the papers. The 2026 rows were checked against the arXiv pages (Dec 2026).
#### Image-goal navigation models 
- Berkeley's models: GNM -> ViNT -> NoMaD
- Input: RGB camera images. The goal is given as a picture of the destination, not as words.
- Small (about 10–30M parameters), so they could run on a laptop (or a small add-on computer) with commands streamed to the robot. Our robot is the Go2 **Pro**, which doesn't have the EDU's onboard Jetson for user code.
- Pretrained on data from many robot types, including legged robots. Open-source code and weights (`visualnav-transformer` repo).
- **ViNT:** navigates to a goal image; designed to be fine tuned for new tasks.
- **NoMaD:** newer; can both navigate to a goal image and explore without a goal while avoiding obstacles.
- Limitation for this project: they don't understand language, so they would need an LLM or another system to turn a verbal request into a goal.

**Language-conditioned navigation models**
- Input: RGB camera images plus a text instruction (e.g. "walk to the end of the hallway and turn left").
- **NaVILA:** vision-language-action model built for legged robots, and it has been shown working on a Go2. Outputs mid-level moves (e.g. "move forward 75 cm") that a separate walking controller carries out.
- **NaVid / Uni-NaVid:** video-based models for following language directions, RGB only.
- **LeLaN:** language-conditioned navigation learned from in-the-wild videos; lighter than the others.
- Most of these are large (around 7–8B parameters), so they would need a laptop or server GPU, with commands streamed to the robot.
- Limitation for this project: they only handle navigation. Actions like "sit down" would have to come from somewhere else (e.g. the Go2's built-in commands).

**How this relates to the project goal**
- No single existing model handles everything (understanding the request, navigating, and doing body actions like sitting).
- A navigation foundation model could be one part of the system. For example, an LLM interprets the request, NaVILA or NoMaD handles the navigation, and the Go2's built-in commands handle actions like sitting.
### Modular Design
Use existing foundation models for language understanding and perception, combined with standard robotics tools for mapping and movement.

1. **Speech to text:** Whisper
2. **Planner:** an LLM turns the request into a sequence of actions
	- i.e. "Walk to the other end of the room and sit down" is turned into `navigate_to("far end of room")`, `sit()`
3. **Environment understanding:** a lidar map plus an open-vocabulary object detector on the camera, so the robot knows what objects are in the room and where. Possible options for this Grounding DINO or OWLv2.
4. **Actions:** navigation on the map, plus the Go2's built-in commands (sit, stand, etc.)

**Possible new contribution (according to Claude):** understanding vague and speaker-relative spatial language, like "the other end of the room," "over there," or "behind me." Most existing work uses clear landmarks ("go to the red chair").
## Hardware Reminder
- Unitree Go2 (Pro)
- RGB (no depth without an attached depth camera)
- LiDAR (rotational - not sure what model specifically)