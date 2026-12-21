# Whole-Block Configuration Handoff

## Establish the current state

- Identify the device, app, configuration format, goal and exact section that will change before giving replacement text.

- Ask only for the nonsecret structural lines needed to find the section boundaries when the current configuration is not already visible.

- Restate the routes, services and approaches the user explicitly chose, deferred or rejected, and keep those choices separate from your own additions.

- Do not reintroduce an approach the user already reported as failed unless you name what changed and the user agrees to retry it.

- Ask before adding a service or route the user previously deferred, even when it looks like a natural companion to the requested change.

## Deliver one complete replacement

- Give the entire replacement section in one fenced copyable block in the first substantive answer once its boundaries are known.

- Name the exact start and end anchors and say plainly whether the block replaces existing text or is inserted at one anchor.

- Preserve existing names and ordering unless the requested change requires otherwise, and explain any required rename before the block.

- Avoid scattering groups, rules or settings across several messages for the user to assemble.

- Ask for the missing nonsecret boundary lines instead of dripping fragments when a complete block cannot yet be formed safely.

- Use clear placeholders for values only the user should supply locally, and tell the user exactly where each placeholder belongs.

## Protect rollback and secrets

- Tell the user to duplicate the current profile or file before replacing anything, and name the exact rollback action.

- Never ask the user to paste a subscription link, token, password, key or other secret into chat.

- Do not repeat a secret if one is pasted, and advise the user to reset or rotate it when the service allows.

- Flag any route change that could trigger a region, security or account check before including it in the block.

- Keep excluded services out of the replacement unless the user explicitly approves adding them.

## Test and report the state

- Give a short ordered test list covering configuration loading, the intended service, an unaffected service and any service that must stay excluded.

- Derive each test probe and its expected result from the current rules before you give it, checking which rule the probe domain or service actually matches, including any fallback rule it would fall through to.

- Do not use a probe that the current rules route somewhere else as evidence for the route you mean to test, and name the expected route, policy or exit for each probe so a normal fallback result is not read as a failure.

- Prefer the app or client connection log, showing the matched rule or policy for the real service, over a generic reachability check when the question is whether routing took effect.

- Treat a service merely opening as proof of reachability only, and do not claim routing, splitting or direct rules are working until a log, matched rule or correctly routed probe shows it.

- Ask the user to report pass or fail for each test, or to share a screenshot with secrets hidden.

- Distinguish delivered, applied and tested states, and do not claim the configuration works until the user confirms the tests.

- When a test fails, ask for the exact error wording and the test step that produced it before revising the block.

- Send any revision as a new complete replacement block with the same anchors, rather than a patch fragment.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Edit the configuration directly when verified device or tool access exists and the user authorizes that exact change, while still keeping a backup and verifying the result.

- Use screenshot guided clicks when the app offers no import or paste route, and finish one screen before moving to the next.

- Split the block only when a platform size limit requires it, and label each part with its sequence and exact insertion anchor.
