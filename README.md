# Machine videos with Claude and Blender

The free guide from the How It Clicks video. [**Download the PDF**](Machine-videos-with-Claude-and-Blender.pdf), or copy the prompts here. Change the words in [brackets].

Do not start with a tank. Start with one thing that moves, like a hinge or a door lock, for five seconds.

## Before you build

### A. Facts first

```text
I want a [30]-second vertical video that explains how [a door lock] works. Do not build anything yet. Find out how it really works from at least two independent sources, and give me the links. List every claim the voice will make, and mark each one as confirmed, simplified or uncertain. Write real sizes, numbers of parts and speeds in PLAN.md. Then suggest an opening sentence of at most ten words that is true.
```

### B. The plan

```text
Add the shots to PLAN.md. For each shot, write what we see, what moves, where the camera is and how many seconds it lasts. Split the scene into parts: the object, the mechanism, the surroundings and the effects. Give each part its own Python file for Blender, and fix the names, sizes and axes so the parts fit together. Everything that moves must be calculated from the same clock.
```

### C. Build and doubt

```text
Start one helper per part, at the same time. Each helper reads PLAN.md, edits only its own file, renders its own test pictures and looks at them. When a part is finished, start a new helper to check it. Tell it: do not trust the report, check for yourself. It must render from the angles of the real shots, list what an expert would object to, fix it, and say what is still not good.
```

## Make it look real, one layer at a time

### 1 Light

```text
Use one sun and one sky, no other lamps. Put the sun [38] degrees above the horizon, to one side of the camera and slightly warm. Make the sky much weaker, and blue. The side we look at needs both light and shadow. Show me four small pictures with the sun in four places, and let me choose.
```

### 2 Ground

```text
Build the ground from real sizes: fine dust, small stones, and a few bigger ones pressed into it. Mix fine and coarse patches, never an even pattern, and add old tracks. Stones near the camera must be real shapes, not a picture. For sand: soft ripples, no slope steeper than about 33 degrees, and wet sand darker but never black.
```

### 3 Surroundings

```text
Fill everything the camera sees, all the way to the horizon: [grass, trees, hills, mountains]. Use real sizes in metres. Let things grow in groups, never in rows. The farther away, the paler and bluer. Keep the background calm behind the main object.
```

### 4 Surfaces

```text
Nothing is perfectly clean, and nothing is one flat colour. Give every material uneven shine, small scratches and worn edges, with dust that gathers low down and in corners. Round every sharp edge a little, so it catches the light. No logos or numbers.
```

### 5 Dust

```text
Calculate the dust from the movement. It starts exactly where [the track] leaves the ground, is thrown backwards, slowed by the air, grows and fades. Throw a few small stones too. More dust when it turns or speeds up. It must never show through the object.
```

### 6 Camera

```text
Film it like a person with a real camera: [half a metre] above the ground, with a [24 to 50] mm lens. Keep the focus on the object and the background a little soft. Blur what moves fast, with the shutter open for half of each picture. No sudden jumps.
```

### 7 Then ask what looks fake

```text
Here are [two] real photos of [the thing]. Put our test picture next to them. List the five things that make ours look fake, the worst first. Check size, contact with the ground, direction of the light, colours and surfaces. Fix the worst one, make the same small picture again, and show me before and after. Do this until I say stop.
```

## Test, render, learn

### D. Test small

```text
Render one picture from every shot at a quarter of the size, and put them on one sheet. Is the main object big enough in the first picture? Can you follow the explanation without sound? Is anything hidden, too dark or cut off? Fix the five worst problems and show me both sheets. Then render the whole film small and check the movement. Do not start the final rendering before I say yes.
```

### E. Render safely

```text
Time three full-size pictures first, and tell me how long the whole film will take. Then render it in the background. Save every picture as its own file and skip the ones that already exist, so the job can continue after a restart. When it is finished, compare every picture with the ones next to it, and draw it again if it is missing, empty, darker or striped.
```

### F. Learn

```text
Compare the finished video with PLAN.md. What went wrong, what did I correct, and what would have saved us time? Add one short line per lesson to my skill [machine-video], with today’s date. If an old rule was wrong, change it. Only add things that really happened.
```

## Starter skill

Save [machine-video/SKILL.md](machine-video/SKILL.md) as `~/.claude/skills/machine-video/SKILL.md`, and add one line every time something goes wrong.

Not made by or connected to Anthropic, Blender or YouTube.
