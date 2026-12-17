---
name: conference-cfp-submitter
description: Submit a speaker's talks to open InfoSec conference calls for papers (CFPs), using the also-here conference list and the speaker's Sessionize profile. Use when a speaker asks to apply to InfoSec conferences, submit talks to open CFPs, or work through the also-here conference list.
---

# Conference CFP Submitter

Use this skill when a speaker asks to apply to InfoSec conferences, submit talks to open calls for papers, or work through the also-here conference list. The speaker is referred to as "the speaker" throughout. Never assume a name, bio, contact detail, or credential. Take every such value from the speaker or from their Sessionize profile.

## Submission log

The log prevents duplicate submissions when this skill is run again later. It is `cfp-submissions.csv` in the root of the repo that contains this skill. It is gitignored: never commit it.

Read it at the start of every run, before Step 1. If it does not exist, create it with this header:

```csv
speaker,conference,edition,talk,length_min,method,cfp_url,status,date,notes
```

- `speaker`: the Sessionize speaker ID, or the speaker's name if there is none. Put no other contact details in the log.
- `edition`: the year the conference takes place, not the year of submission. A new edition is a new conference, so last year's entry does not block this year's CFP.
- `status`: `attempting`, `submitted`, or `failed`.
- `date`: the date of the last status change, as YYYY-MM-DD.
- Quote any value that contains a comma or a quotation mark.

Write one row per talk per conference edition:

1. Just before the final submit or send, after the speaker confirms, add the row as `attempting`.
2. Once the form or email shows it went through, immediately change the row to `submitted`. Do not save log updates for the end of the run.
3. If it clearly did not go through, change the row to `failed` and put the reason in `notes`.

Use the log to decide what to submit:

- `submitted`: never submit that talk to that edition again, unless the speaker explicitly asks. Match on meaning, not exact text: "BSides 312" and "Bsides312" are the same conference, and a retitled talk is still the same talk. If unsure, ask.
- `attempting`: an earlier run stopped partway, so the talk may have been submitted. Check the CFP account or the confirmation email, or ask the speaker. Never resubmit on a guess.
- `failed`: fine to try again.
- Talks already submitted count toward a conference's limit on the number of talks.

Never delete rows or recreate an existing log. If it cannot be read or written, stop and tell the speaker before submitting anything.

## Step 1: Ask for everything up front

Before touching any form, ask the speaker once, in a single message, for everything you need. Do not ask again later unless something new comes up. Ask only for values you do not already have.

1. Their Sessionize JSON API URL, which looks like https://sessionize.com/api/speaker/json/<speaker-id>. Include these directions when asking: in Sessionize, in the "Speaker" section of the left-side menu, click "Embed on your Blog" and copy the "Simple JSON API" URL. Fetch the talk list from it and show the talks found.
2. Which talks to submit from that list. Accept "all" as an answer. Confirm each chosen talk's title, abstract, and length window.
3. Priority order: how the chosen talks rank, even if the answer was "all", and which conferences to prioritize.
4. Which of the chosen talks are "short". Conferences often offer a long slot (45-60 minutes) and a short slot (20-30 minutes), so explain this when asking. A talk can be both if the speaker says it works at either length.
5. Conferences to exclude. Show the conference names from the local `README.md` so the speaker can pick. Accept names, or rules such as "nothing outside the US" or "only cons that cover travel". "None" is a valid answer.
6. Contact details (email, phone, city, employer, handle). Take the bio from Sessionize, and ask for it only if it is missing there.
7. Prior speaking history: whether to say they have presented before, and a link to a prior talk video, if any.
8. Headshot link and a link to the talk deck or outline folder, if any.
9. Presentation format: remote or in person, and whether slides will be provided.
10. Standing answers to their questions, for example travel accommodation needs, recording permission, media interview permission, and sponsor or company-sponsor permission.
11. Technical requirements for the room, if the speaker has any to state. Ask for them rather than assuming them.
12. If the log has no rows for this speaker: any upcoming conferences they have already submitted to, and with which talks. Log these as `submitted`.

## Step 2: Build the conference list

Take every conference from the local `README.md` in the root of the repo that contains this skill. Always read the local file, never the copy on GitHub. Then remove every conference the speaker excluded, by name or by rule. If it is unclear whether a rule covers a conference, ask. Check the live CFP status of every remaining conference on its own site or CFP page. The list may be outdated, so do not rule a conference in or out based on its listed dates, stars, or section.

Check each open CFP against the submission log, and drop any talk already submitted to that edition. Show the speaker the remaining open CFPs and let them exclude more before you submit anything. Then submit to every open CFP that is left, following the talk-selection and permission rules below. Work in the speaker's priority order. Keep a status table as you go.

The speaker can exclude a conference at any point in the run. Never submit to an excluded conference, and report it as skipped.

## Talk-selection rules

Apply these rules using the lengths the speaker gave you. Do not assume any particular talk titles or lengths.

- Consider only the talks the speaker chose to submit.
- Match talks to slots: the talks the speaker marked short go in short slots (20-30 minutes), and the rest go in long slots (45-60 minutes). If a conference offers only one slot type, consider only the talks that fit it.
- If a conference accepts all of the talks that fit, submit all of them.
- If a conference limits the number of talks, submit the highest-ranked talks that fit, up to the limit. Go by the speaker's ranking, not by talk length.
- Where a form requires a time, choose the longest option that fits within the talk's length window.
- Always submit the talk at the length the speaker stated. Do not submit a talk at a length outside its window.
- Submit talks in the speaker's priority order.
- Do not rewrite the speaker's outline. Provide an outline only if the form asks for one, and build it only from material the speaker provides.

## Description and bio rules

- Use the talk description from Sessionize exactly as written. Do not add, remove, or reword anything.
- Never volunteer information that is not in the Sessionize description or bio. This covers running time, technical requirements, speaking history, residence, and disclaimers or content notes such as "No live demos, no release of tools, no 0-day disclosure". Provide such a detail only when the form or call explicitly asks for it, and only in the field or answer that asks. Do not put it in the description, the bio, an outline, a general notes or comments field, or an email.
- Use the speaker's full bio from Sessionize exactly as written.
- Shorten a description or bio only when the full text does not fit the field's character limit. Then write a synopsis that is as long as the limit allows, using only what the original says. Check that it fits, and show it to the speaker when confirming the submission.

## Permission rules

- Never type passwords or verification codes. The speaker signs in personally or uses their own password manager.
- Create accounts only with the speaker's explicit yes, one account at a time.
- Send emails only with the speaker's explicit yes for each email. Show the recipient, subject, and body before sending.
- Enter personal data only into the official CFP forms of conferences from Step 2, or other forms the speaker directs you to, and only with the values they gave you.
- Never put personal data in URL parameters.
- Before the final submit on any form, confirm the talk, the length, and the conference with the speaker. Some forms lock after submission, so a wrong talk cannot be swapped out.
- Accept terms and conditions and confirm availability only if the speaker has told you to do so, either now or as a standing answer.
- Ask before messaging any conference administrator on the speaker's behalf.

## Platform notes

- Google Forms with a length radio (for example 25 or 55 minutes): pick the option that matches the talk. Check it before submitting, because a wrong entry may not be deletable.
- pretalx: check the track and its duration. Choose the track matching the talk's length.
- RootedManager (cfp.rootedcon.com): choose the Duration dropdown. Set Language to match the talk. Tick any "Propose" checkbox explicitly, since it is not ticked by default.
- Sessionize-based calls: open each session's edit page and check title, abstract, and length before submitting. If the form has no duration field, leave the running time out.
- Email-only calls: send one email per talk, with the speaker's name, the talk title, and the description and full bio from Sessionize. Add anything else, including the talk length, only if the call explicitly asks for it.
- Forum-style applications (multi-step, with an account): create the account only with permission. Check the presentation language, content classification, and slide-deck options before submitting. Some calls allow only one proposal per account, and the form locks after submission.
- Speakers who must confirm participation after acceptance: remind them to confirm on the session page. Do not confirm on their behalf.

## Gmail tips

- When composing, click the body to type. Clicking the subject line once can drop the text into the To field. If that happens, clear the To field with End then Backspace, since Ctrl+A did not work in testing.
- Check the recipient and subject before sending, and get explicit permission first.

## Tracking and reporting

This table is for reporting on the current run. The submission log is the lasting record.

Keep a table with: conference, talk, length, method (form, email, Sessionize, pretalx, other), status (submitted, already submitted, pending, not open, skipped), and follow-up. At the end, report what was submitted, what was skipped and why, and what the speaker must do personally (for example, a participation confirmation or any sign-in). List results; do not narrate each check.
