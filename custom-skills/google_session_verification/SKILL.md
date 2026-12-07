# Verify Google Session Before Reporting Sign Out

## Retry in the shared browser first

- Open the service again two or three times before you judge the session, and wait briefly between tries because a first load can show the account screen by mistake.

- Use the same default shared-browser profile for every retry, and do not log out or clear cookies while you check.

- Treat a sign-in screen after retries as a prompt to check another browser, not as proof that the account session ended, because retries alone did not settle the check when the phone browser was still signed in.

## Check the smartphone browser before you report

- Open the same service in the smartphone-side browser before you report a sign-out, when that browser is available.

- Treat a signed-in view on the smartphone browser as a live session on that browser only, and treat a sign-in screen in the shared browser as a problem with that browser only, because the two sessions are separate.

- Do not report that Google is signed out in general when the smartphone browser is still signed in, even when the scheduled check kept showing a sign-out view in the shared browser.

## Try the work in the phone browser, then report the shared browser only

- When the smartphone browser is signed in, try the work that needed the session in that browser first.

- Continue the work there when it proceeds, and do not ask the user to sign in again for that work.

- Report a sign-in request only when the work still cannot proceed in the phone browser or still needs the shared browser, and say plainly that the shared browser shows a sign-in screen while the smartphone browser is still signed in.

- Say which browser and which services you checked and how many times you retried, so the user can see the check was thorough and which browser needs sign-in.

## When a sign-in is actually needed, open the screen on the phone automatically

- When the phone browser itself is signed out and the user needs to sign in, open the service's sign-in screen (account chooser) in the phone browser and leave it open, automatically and without waiting to be asked (user instruction, 2026-11-17: 「これから自動でスマホ側で開いて」).

- Do this for every service and every check, including the scheduled session checks: the phone browser is where the user takes over, so a sign-in screen left only in the shared (cloud) browser does not satisfy this rule.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to open the service on their phone and confirm the signed-in view when you cannot reach the smartphone browser yourself.

- Check a second Google service such as Keep when Recorder shows a sign-in screen, because the two services can disagree about the same session.
