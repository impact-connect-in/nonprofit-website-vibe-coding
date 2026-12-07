# A worked sample, step by step

<img src="images/walkthrough.svg" alt="Six steps of a worked sample for a made-up NGO" width="100%">

**This is a made-up sample.** "Sunrise Learning Trust" is not a real NGO. It shows the flow only. There are no screenshots of a real site here, because we did not build one.

## 1. The NGO
Sunrise Learning Trust runs free evening tuition for children in one town. It has no website. The trustee, who is not a programmer, picks **Path A** in the [README](README.md).

## 2. First draft
She uses the "School or tuition NGO" prompt from [FIRST-PROMPTS.md](FIRST-PROMPTS.md) in a free AI builder. She gets a preview with five pages. She clicks through all of them on her phone.

## 3. Run the checks
She pastes three prompts from [PROMPTS.md](PROMPTS.md): forms and login, privacy and DPDP, public files. Sample answers might look like this:

| Check | Result | Meaning |
|---|---|---|
| Forms and login | FAIL | The enquiry form has no spam check |
| Privacy and DPDP | FAIL | No notice next to the form |
| Public files | PASS | Made-up URL returns a proper 404 |

## 4. Fix, one by one
She replies to the AI: "Fix this FAIL. Change a preview copy only. Show me proof." She reads the proof (the form code shows a spam check and a one-line notice).

## 5. Re-check
She pastes the same two prompts again. Both say PASS. She then runs the rest of the checklist.

## 6. Publish and keep care
She publishes on the free address (see [HOSTING-AND-DOMAIN.md](HOSTING-AND-DOMAIN.md)), downloads a backup, and sets a monthly reminder for the [care routine](MONTHLY-CARE.md).

## Honest limits
- Real results vary. An AI may need several tries for each fix.
- The table above shows sample answers, not a real test.
