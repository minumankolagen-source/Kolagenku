# Animation Styles for Muse

## When this skill applies

- Use this skill when the user asks for an animation, an animated image, a short video or a prompt in one of the ten styles in [references/styles.md](references/styles.md).

- Use this skill when the user asks to restyle an existing scene or result in another of the ten styles, or to compare the same scene across several styles.

- Treat pixel art, PS2 style, comic art, Lego style, claymation, paper cutout, retro anime, low poly 3D, risograph and miniature diorama as the core style set.

## Build the request

- Pin down the scene before writing anything, in one short base description that names the subject, the action, the setting and the mood.

- Reuse the base description word for word across styles, so a set of results stays comparable and the subject stays recognisable.

- Ask one short question only when the subject or the style is genuinely unclear. Otherwise pick a sensible subject from the conversation and carry on.

- Default to a vertical 9 to 16 frame, a gentle camera push in and a seamless loop when the user gives no format. State the defaults you used in one line.

- Default to about five seconds for a video when the user gives no duration.

## Write the prompt

- Build every prompt in this order, subject first, then style, then motion, then camera, then format.

  - Subject: the base description, unchanged.
  - Style: the style recipe from [references/styles.md](references/styles.md), with its materials, palette, texture and frame rate cues.
  - Motion: what moves, how it moves and what stays still.
  - Camera: one simple move only, such as a push in, a slow orbit or a locked off shot.
  - Format: aspect ratio, duration or loop, and resolution cues the target tool understands.

- Write the prompt in English unless the user asks for another language. Prompts in English travel best across image and video tools.

- Keep one style per prompt. Never blend two style recipes in a single generation, because the result turns muddy.

- Add a short negative line only when the tool supports one, naming what the style must avoid, such as smooth 3D render for pixel art or photorealism for comic art.

## Produce the result

- Give the finished prompt in chat when the user only asked for a prompt. Stop there and offer to generate it.

- Generate a keyframe image first when the user wants an actual animation and no starting image exists. Use the media generation tools available in the conversation and present the image for a quick check when the style is new to the user.

- Generate the video from the approved prompt or keyframe when the user wants the animation itself. Present the finished file in the same reply that reports it.

- Honour a user supplied image as the starting frame or the style reference when one is attached, and describe what you kept from it when you report back.

- Report honestly when a style is an imitation rather than the real craft. Claymation, Lego style and miniature diorama results are generated look alikes, not real stop motion or real models.

## Restyle and compare

- Restyle by keeping the base description, the motion and the camera, and swapping only the style recipe.

- Present a comparison set in the order of the core list in [references/styles.md](references/styles.md), so the user can scan it against the list they already know.

- Offer the nearest core style when the user names a style outside the set, and say plainly that it is the nearest match. Map retro game to pixel art, blocky toy to Lego style, print poster to risograph and tiny model world to miniature diorama.

## Inspiration and limits

- Credit the shape of this skill to the public GitHub skill deenukhan/animation-styles, which draws 39 styles in code with Remotion for Claude Code. This Muse version is original work written for prompt based image and video generation, and it copies no code or text from that repository.

- Prefer this prompt based route for quick social clips and style exploration. Prefer a code drawn route such as Remotion when the user needs exact repeatable vector output, frame level control or a long explainer format.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for finding other animation skills, reading their SKILL.md files and saving this skill or its prompts to the user's Kolagenku repository when the user asks.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Generate two or three favourite styles first when the user is undecided, instead of all ten at once, so they can pick a direction before spending more generations.

- Lock the base description and generate a still in each candidate style when the user wants to choose a look for a series. Stills are faster to compare than videos.
