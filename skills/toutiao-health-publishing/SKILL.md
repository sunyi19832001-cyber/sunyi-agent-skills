# Toutiao Health Popularisation Publishing

## Audit a third party draft before you trust it

- Treat every draft from Gemini, WorkBuddy or another writer as unverified until you check it yourself.

- Check each percentage, rate and number against a source you can name and remove or soften any number you cannot verify.

- Check each single case and each clinical claim the same way and soften a case you cannot verify instead of presenting it as proof.

- Check each reference for a real author, journal, year and working identifier and remove any reference that returns a dead link or a mismatch.

- List every claim you changed and why, so the user can see the audit before the rewrite.

## Count the title and shape the article

- Count every proposed title in characters before you offer it and keep the title at 30 characters or fewer.

- Offer only titles that already fit the limit and say the character count beside each title you offer.

- Write in the user's own voice with short direct sentences and a clinical tone and keep the language plain and free of stock AI phrasing.

- Use short paragraphs, numbered bold subheadings and highlighted key data, with a picture for each screen where the layout allows it.

- Keep any closing comment prompt to a plain question about the topic and leave out asks to follow, forward or share.

## Pre-check moderation triggers before delivery

- Scan the title and body for repeated colloquial or slang terms for body parts and replace repeats with plain clinical wording that still sounds like the user.

- Scan for drug, plaster, supplement and treatment product mentions and keep only the generic category the education point needs, with no product box, brand push, purchase cue or sales style dosage framing.

- Read the closing lines as a moderator would and remove an author biography that pairs workplace, job title and specialties with a follow or forward ask, because that pairing reads as traffic advertising.

- Prefer deleting the closing biography altogether and, when the user wants one kept, verify the current job title from memory before delivery and keep it apart from any reader action ask.

- Check the platform default checkboxes and switches before publishing and report any default you changed or left on.

- Show the trigger pre-check result with the full text you send for approval and name each phrase you removed or softened under the three trigger classes above.

- Ask for the full submitted text before diagnosing a block or drafting an appeal, then map the likely triggers in that exact text instead of guessing from the block notice alone.

- Deliver a cleaned copy ready version after a block, keep the medical disclaimer, and state that the result stays unknown until the user republishes and reports back.

## Check every image before you publish

- Name the source of every image, such as GPT generated, a free image library or a screenshot, before you use it.

- Crop out black borders and English labels from screenshots and do not use a screenshot as an article illustration when a clean image is available.

- Check that each image matches the section it illustrates and that no image carries text the article does not support.

- Confirm with the user that generated images carry no copyright problem and keep that confirmation in the article record.

## Get full text approval and verify the live post

- Show the user the full text, the chosen title with its character count, the word count and the image list before anything is published.

- Publish only after the user approves that exact full text and do not publish a changed title, image or paragraph without fresh approval.

- Save the article as a draft first when the platform allows it and read the saved draft back before you publish it.

- Read the live post back after publishing and report the live link, the word count and the image count, and name any item that still needs fixing.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Toutiao](https://www.toutiao.com/) for publishing and reading back the live article. Carry the exact approved text, title and images into `browser.browse` and verify the live link, word count and image count there.

## Alternatives for better results

- Ask the user for the missing header items, such as the corresponding author email, funding, ethics statement and conflict of interest statement, before you call a medical draft complete.

- Offer a plain text version with images listed in order when styled layout keeps failing so the user can rebuild the layout in the editor.

- Change one thing at a time across articles, such as the title length or the image source, so the result shows what made the difference.
