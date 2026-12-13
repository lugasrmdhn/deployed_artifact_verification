# Deployed Artifact Verification

## Treat a local pass as unproven

- Never report a local build test as proof that the deployed link works.

- Keep local results and live results in separate words when you report them, and name which one each result came from.

- Treat a count such as 67 passing local checks as evidence about the local build only, never as evidence about the link the user opens.

## Verify the deployed URL itself

- Open the exact deployed URL the user will open, using `browser.browse` with a live browser task.

- Check the URL in a phone viewport and in a desktop viewport, and read the screenshots yourself before you report the result.

- Confirm the served version matches the version you claim by checking a visible version marker, a changed element, or a deployment timestamp, and do not rely on the build name alone.

- Run the main flow on the deployed URL, including the primary action such as Play, submit, or buy, and confirm it responds.

- Check that the main content is visible, that no element sits in the wrong place or floats above the ground, and that no placeholder stands in for real content.

## Say plainly when you cannot open the link

- If the virtual machine cannot open the deployed URL, say so before you send the link, and label the work as local only.

- Never quote a local pass as live proof when the live check did not happen, and never let a cache excuse stand in for a fresh check.

- Ask the user to confirm what they see only after you state what you could and could not check yourself.

## Re-check after share or publish

- After a share, publish, approval, or redeploy step, open the returned URL again and confirm it serves the claimed version before you send it to the user.

- If a share card times out or an approval step is retried, treat the live link as unverified until a fresh open confirms the new version is serving.

- When the user reports a defect on the live link, open the live URL first and reproduce it there before you rerun local tests.

## House adaptation — how lugas works

- This is lugas's anti-lalai rule applied to everything, not just web links: report done only after verifying the FINAL artifact or state itself — the published post read back on the platform, the on-chain receipt (status 0x1) plus the verified balance, the deployed page opened at its real URL. A builder log, a job's PASS claim, or a transaction hash alone is never evidence.
- Report briefly in casual Indonesian, and keep the local-vs-live distinction explicit in one line (e.g. "lokal lolos, live belum dicek") instead of blending the two.
- When lugas reports a defect, reproduce it on the live artifact first before changing anything.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Add a visible build or version marker to the deployed page so a later check can tell at a glance which version is serving.

- Keep the local test suite for catching regressions, and keep the live check as the only gate for sending a link as verified.
