# Portfolio Website

## Settle the content and keep a removal list

- Build for the outcome the user named, such as a client seeing the page and giving work directly. Put the strongest proof of experience near the start, then a clear contact action, instead of opening with decoration.

- List the work categories in the order the user gives and define each category by the work itself. Give every category its own section with a professional image that shows that work, not a generic stock picture with a caption pasted over it.

- Write the bio in the person and register the user asks for, such as first person and medium rather than overly professional. Check every pronoun and verb against that choice before delivering, because a copy-ready bio in the wrong person is a visible error.

- Keep a running removal list of everything the user tells you to take out, such as an employer name, a total-experience figure, a work category or a stock phrase. Search the whole page for each removed item after every rebuild, since a fresh section or a more advanced bio tends to bring removed items back.

- Treat facts the user corrected once, such as a language level, a connection speed or which projects the experience covers, as settled. Do not let a later redesign quietly revert them to an older value, and flag any fact you cannot confirm instead of restating it.

- Use the exact contact address and capitalisation the user gives for mail actions. Make a hire or contact button open a mail compose window to that address when the user asks for it, and test the link rather than assuming it works.

- Keep a downloadable contact card valid. Put each field on its own line, keep notes out of the address field, and check the card imports before offering it.

## Make the first cut finished and check it rendered

- Make the first version feel finished and premium rather than minimal. A weak first cut costs several rounds of corrections, so spend the effort on strong images, clear type and complete sections before the first delivery.

- Look at the rendered page yourself, section by section, before saying it is ready. Check that no panel is clipped, no name or label is cut off at an edge, and every detail the user asked to show is actually visible without a hidden interaction.

- Fit any labelled overlay box tightly around only the object it labels. A box that covers neighbouring objects or floats over empty space reads as wrong labelling, especially on a page selling labelling skill.

- Keep overlay labels and panels clear of the user's face in photos. Move the label to the side the user indicates and confirm the face is fully visible in the rendered result.

- Verify every image actually loads in the rendered page and again on each published copy. A broken or blank image slot is a defect to fix, not a loading delay to explain away.

- Build animation to the exact motion the user specifies, such as moving only with mouse or scroll speed within a stated multiplier and a stated gauge range. Confirm the motion runs in the rendered page, since a static picture of a moving thing does not satisfy a request for movement.

- Apply a correction such as bigger, clearer or more professional decisively in the next version. When the user calls a version beginner-like, raise the whole finish rather than adjusting one element.

- Run a full error pass when the user asks for one, and also before any upload. Cover spelling, clipped text, hidden details, broken images, dead links and the removal list, then report what you found and fixed rather than only saying all errors are fixed.

## Back up before changing and keep the old version

- Save a dated backup of the current version before any major change, without waiting to be asked each time. Keep the previous version stored where the user can reach it, and say where the backup is.

- Upload the backup to the place the user chose for backups when they ask for it, and confirm it is visible there before saying it is stored.

- When a build or edit step fails, check the saved state of the page before rebuilding. Repeating a build that partly landed can overwrite good work or duplicate sections.

## Publish to every place and verify each one

- Treat each publishing destination as its own task with its own confirmation. A page live on one host does not prove the profile link, the thumbnail or the second host updated. Find the connector doc for a host such as GitHub or Vercel with `muse.connector_search` before publishing there, and follow it for that host.

- Distinguish the fields a profile site offers, such as a featured link thumbnail, a profile photo and a contact-info link. Name the exact field you changed in each update, because removing or adding the wrong one forces confusing reversals.

- Open each published address after uploading and check the live page itself, including images, the contact action and the newest change. Report each destination separately with its link, and name any destination still pending or unverified.

- When an upload fails partway, check whether it landed before retrying. Confirm the final version on the live page matches the version you meant to publish.

- Send the user the live links in the same message that says publishing is done. Never say uploaded everywhere while one destination is only assumed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [LinkedIn](https://www.linkedin.com/) for adding the portfolio link to a profile. Carry the exact live address and which profile field it belongs in into `browser.browse`, and verify the link and its thumbnail are visible on the profile afterwards.

## Alternatives for better results

- Research a few strong portfolio examples and show samples when the user wants to choose a direction, then build in the chosen style rather than guessing.

- Offer a copy-ready short bio beside the page bio when the user also needs text for profiles and applications, keeping the same person, register and removal list.
