# Clarify Event Scope Before Answering

## Clarify the scope first

- Ask one short question when an event question gives no scope, and offer the two choices that decide the answer.

- Ask whether the user means their own calendar or public events in the world around them before you list anything.

- Ask whether the user means a one-off event on a date or an ongoing class, school or regular activity when the wording could mean either.

- Do not default to the personal calendar when the user only says events, and do not default to weekend one-off events when the user only says sports or classes.

- State the scope you are using in the first line of the answer when the user already gave it, so a wrong assumption stays visible and easy to correct.

## Separate one-off events from ongoing activities

- Treat a dated happening with a start time as a one-off event, and treat a recurring class, school or community group as an ongoing activity.

- Check the date, the place and whether it repeats before you call something a weekend event.

- Name the fee, the frequency and how to join for an ongoing activity, because those decide whether it fits.

- Keep a one-off list and an ongoing list apart instead of mixing them in one answer.

## Answer in the confirmed scope

- Search only inside the scope the user confirmed, and say which calendars or sources you checked.

- Use `muse.create_options` when the user only needs to pick between the scope choices you offered.

- Offer to switch scope at the end of the answer, such as checking the personal calendar next or looking for ongoing classes instead.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask about the area and the travel range together with the scope when the user has not named a place.

- Offer a narrower follow-up, such as free activities or a single sport, when the first answer is too broad.

- Check the official page of a venue or organiser for current dates and fees before you present a class as ongoing.
