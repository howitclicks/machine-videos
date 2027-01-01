# Machine videos with Claude and Blender

The free guide from the How It Clicks video. [**Download the PDF**](Machine-videos-with-Claude-and-Blender.pdf), or copy the prompts here.

Install Blender, and start one chat in Claude Code (the Code tab in the desktop app) in a new, empty folder. Paste the prompts in this order, one at a time. Change the words in [brackets].

Do not start with a tank. Start with one thing that moves, like a hinge or a door lock, for five seconds.

*Updated 1 January 2027. We tried the first version on a door lock, then rewrote what did not work: see page 4 of the PDF. We have tried the new A and B on a door hinge, but not the rest. We have not tried number 7, which needs your own photos.*

## Before you build

### A. Facts first

```text
I want a [5]-second vertical video
that explains how [a door lock, the
kind with a small flat key,] works. Do
not build anything yet. Find out how
it really works from at least two
independent sources, and give me the
links. Write the words the voice will
say, at most 2.5 words per second, and
what we see while it speaks. The first
sentence must be true and short, at
most [six] words. List every claim in
the voice and in the pictures, and
mark each one as confirmed by two
sources, simplified or uncertain. Put
it all in PLAN.md, with real sizes,
numbers of parts and speeds. If you
cannot find a number, say so and mark
your own choice as a guess. Use plain
words, and wait for my answer.
```

### B. The plan

```text
Add the shots to PLAN.md. For each
shot, write what we see, what moves,
where the camera is and how many
seconds it lasts. Split the scene into
parts: the object, the mechanism, the
surroundings and the effects. Give
each part its own Python file for
Blender, plus one shared file for
sizes, names, axes and the clock, and
one that puts everything together.
Everything that moves must be
calculated from that one clock. Then
build a first rough version. Look at
one small picture from every shot, fix
what is wrong, and show them to me.
```

### C. Build and doubt

```text
Start one helper per part, at the same
time. The goal: it looks like [real
metal and wood] filmed close up, and
it is easy to understand on a phone.
Each helper reads PLAN.md, edits only
its own file, and tests it together
with finished copies of the other
parts, in its own picture folder. When
a part is finished, start a new helper
to check it. Tell it: do not trust the
report, check for yourself. It must
render from the angles of the real
shots, list what an expert would
object to, fix it, and say what is
still not good. Then put everything
together and show me one picture from
every shot, with a short summary in
plain words.
```

## Make it look real, one layer at a time

Skip the layers that do not fit your object. A door lock needs 1, 3, 4, 6 and 7.

### 1 Light

```text
Use one sun and one sky, no other
lamps. Only signs and arrows may glow.
Put the sun [38] degrees above the
horizon, to one side of the camera and
slightly warm. Make the sky about ten
times weaker, and blue. The side we
look at needs both light and shadow.
Use Cycles, in the small pictures too.
Show me four numbered pictures with
the sun in four places, each with
every camera angle we use. Recommend
one, and let me choose.
```

### 2 Ground

*Only outdoors.*

```text
Build the ground from real sizes: fine
dust, small stones, and a few bigger
ones pressed into it. Mix fine and
coarse patches, never an even pattern,
and add old tracks. Stones near the
camera must be real shapes, not a
picture. For sand: soft ripples, no
slope steeper than about 33 degrees,
and wet sand darker but never black.
```

### 3 Surroundings

*Tank: grass, trees and hills.*

```text
Fill everything the camera sees with
what would really be there: [a hallway
with a calm wall and a floor, sun from
a window we don’t see]. Use real sizes
in metres. Keep it calmer, softer and
a little darker than the main object,
but never black or empty. Outdoors:
let things grow in groups, never in
rows, and the farther away, the paler
and bluer.
```

### 4 Surfaces

```text
Nothing is perfectly clean, and
nothing is one flat colour. Give every
material uneven shine, small scratches
and worn edges, with dust that gathers
low down and in corners. Round every
sharp edge a little, so it catches the
light. No logos or numbers.
```

### 5 Dust

*Only if something throws up dust.*

```text
Calculate the dust from the movement.
It starts exactly where [the track]
leaves the ground, is thrown
backwards, slowed by the air, grows
and fades. Throw a few small stones
too. More dust when it turns or speeds
up. It must never show through the
object or hide what we explain.
```

### 6 Camera

*Tank: half a metre above the ground.*

```text
Film it like a person with a real
camera, [as close as you would hold a
phone], with a [24 to 50] mm lens.
Keep the shots we agreed on. Keep the
focus on the object and the background
a little soft. Blur what moves fast,
with the shutter open for half of each
picture. No sudden jumps inside a
shot.
```

### 7 Then ask what looks fake

```text
Here are [two] real photos of [the
thing]. Put our test picture next to
them. List the five things that make
ours look fake, the worst first. Check
size, contact with the ground,
direction of the light, colours and
surfaces. Fix the worst one, make the
same small picture again, and show me
before and after. Then wait for my
answer.
```

## Test, render, learn

### D. Test small

```text
Render three small pictures from every
shot, from the start, the middle and
the end, and put them on one sheet. Is
the main object big enough in the
first picture? Can you follow the
explanation without sound? Is anything
hidden, too dark or cut off? Fix the
five worst problems and show me both
sheets. You may move the camera a
little, but tell me. Then render the
whole film small, in less than [20]
minutes, and measure that nothing
jumps or stands still. Compare it with
PLAN.md, and check when every sign and
arrow turns on and off. Tell me which
file to play. Do not start the final
rendering: I will ask for it.
```

### E. Render safely

```text
Time three full-size pictures first,
and tell me how long the whole film
will take. If it is more than [two]
hours, ask me first. Then render it in
the background. Save every picture as
its own file and skip the ones that
already exist, so the job can continue
after a stop. When it is finished,
compare every picture with the ones
next to it in the same shot, and draw
it again if it is missing, empty,
darker or striped. Try this check on
the small film first. If a picture
comes out the same twice, keep it.
Then join the pictures into final.mp4,
and tell me where it is.
```

### F. Learn

```text
Compare the finished video with
PLAN.md. What went wrong, what did I
correct, and what would have saved us
time? Add at most [five] short lessons
to my skill [machine-video], with
today’s date. If an old rule was
wrong, show me the old and the new
line before you change it. Only add
things that really happened.
```

## Good to know

- **Read PLAN.md before you go on.** Ask Claude to open it for you. A wrong lock is cheap to fix there, and expensive later.
- **Short answers are enough.** “Number 4”, “yes” or “darker” is a good reply.
- **Each step takes time.** Our five-second lock took 2.5 hours: 10 minutes for A and B, 20 for C, 50 for the look and D, and 65 for E.
- **On the $20 plan? Change step C.** Add at the end: “But do the parts yourself, one by one, and use one helper to check it all.” Eight helpers use a lot.
- **The film has no sound.** Before D, ask for the voice, and fit the shots to it. After E, ask for sounds and captions. We did not do this for the lock.
- **Keep the computer awake.** Plug it in, leave it open, and turn on “Keep computer awake” in Claude’s settings. After a restart, write: “Continue the final rendering.”

## Starter skill

Before prompt A, copy the text in [machine-video/SKILL.md](machine-video/SKILL.md) into the chat and ask Claude to save it as `~/.claude/skills/machine-video/SKILL.md`. Add one line every time something goes wrong.

Not made by or connected to Anthropic, Blender or YouTube.
