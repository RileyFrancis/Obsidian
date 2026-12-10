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
#### Image-goal navigation models 
- Berkeley's models: GNM -> ViNT -> NoMaD
- Input: RGB camera images. The goal is given as a picture of the destination, not as words.
- Small (about 20–30M parameters), so they could run on a laptop (or a small add-on computer) with commands streamed to the robot. Our robot is the Go2 **Pro**, which doesn't have the EDU's onboard Jetson for user code.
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