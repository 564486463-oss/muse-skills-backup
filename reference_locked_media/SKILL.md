# Reference Locked Media

## Lock the specification before generating

- Write down the locked traits before the first generation or the next revision. Cover face shape, body shape, hair, age, markings, clothing, relative height, position, pose, gaze direction and what must stay out of the frame or off the face.

- State the locked traits back in one short list when the user has already corrected a version. Generate only after that list matches what they said, so they do not have to quality check the same drift again.

- Treat relative scale as a number or a body landmark, not a mood. Say how tall each subject stands against the other, such as reaching the thigh, waist or chest, and repeat that landmark in every later version.

- Treat gaze and posture as literal directions. Name who looks at whom, who looks down, where the eyes land and whether subjects walk side by side or one behind the other.

- Keep atmosphere behind the subjects unless the user asks otherwise. Fog, smoke, rain and blur belong in the background and must not cover a mouth, eyes or another trait the user is checking.

## Choose references that agree with each other

- Pass only the reference images the new image or clip needs. Extra references pull in traits the user did not ask for.

- Drop a reference that contradicts a locked trait. A photo with an open mouth or tongue out can bring back the wrong mouth color and shape even when the words say closed mouth.

- Prefer several clear angles of the same subject over one dramatic shot when likeness matters. Check that the angles agree on body shape and markings before using them together.

- Make a scale anchor still when two subjects share the frame and their size ratio matters. Get that still right before spending on video or a batch of frames.

## Generate in approval sized steps

- Do text work first when quota or cost is a concern. Scripts, shot lists and trait lists are cheap and they stop expensive generations from guessing.

- Generate one still, character sheet or keyframe and wait for the user to approve it before making video, a batch or the rest of a series, unless the user explicitly asked for the batch or told you to proceed. Silence is not approval.

- Change only the trait the user corrected in a revision. Keep every other locked trait named in the brief, because fixing one trait often drifts another.

- Stop and ask before another paid or quota heavy generation when the last version missed a named trait and the user has not said to try again. Offer the choice in plain words.

- Use `media.image_gen` for stills and the available video tool for clips. Pass the chosen references on every call that needs them, since the model does not see this conversation.

## Check the result yourself

- Read the generated still with `muse.read` before sending it. Compare it trait by trait against the locked list instead of judging whether it looks roughly right.

- Extract and read frames from the start, middle and end of a video before sending it. Check face, body shape, markings, mouth, relative height and gaze in each frame, since drift often appears partway through.

- Say plainly when a version still misses a trait the user named. Do not present it as fixed, and do not bury the miss under praise for the rest of the frame.

- Convert the delivery copy to JPG when a webp image may not display for the user. Keep the original file and send the JPG so the review round is not lost to format.

- Report what changed, what you checked and what still needs the user to decide. Keep unapproved versions labeled as unapproved.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use an approved still as the reference for later scenes in the same series. It carries the approved traits better than the original photos alone.

- Split a series into one approved keyframe per scene before animating any of them. A wrong pose is cheaper to fix as a still.

- Keep a short trait list beside the project files and update it with each correction the user makes. Later sessions then start from the approved traits instead of rediscovering them.
