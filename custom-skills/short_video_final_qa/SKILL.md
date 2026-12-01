# Short video final QA gate

## Scan every frame

- Run a blank frame scan over the full rendered file before you pass it.

- Do not rely on a few sampled frames to clear a scene transition.

- Inspect the window where one scene changes to the next with your own eyes.

- Re scan after any re render and compare the new file before you approve it.

## Verify audio and timing

- Measure audio level silence and duration from the final file.

- Check that the sound bed plays through the end card and that no dead tail remains.

- Treat a limiter or audio only fix as unproven until you measure the final file again.

## Check cards and text

- View the hook card mistake card and end card frames from the final file.

- Check that text stays readable over the image in every card frame.

- Check that the cover frames match the approved cover choices.

## Report the gate

- Report frame count blank scan result audio measures and the frames you viewed.

- Name any frame you could not verify instead of calling the video absent or clean.

- Pass the video only when the scan and the visual checks agree.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When a render tool can emit a frame manifest, use it to target the transition windows first and still scan the full file.
