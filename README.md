# Process Pilot

Plain-language walkthroughs for civic processes people are afraid of getting wrong. Answer a few questions, get a verdict and a prefilled form. Nothing is ever submitted for you, the final click is always yours.

Generalized from [Tiva](https://github.com/AmirshayanHamidin/tiva), a shipped nonresident tax and immigration paperwork tool.

## Run it

Open `index.html`. That is the whole build step. No framework, no install, deploys to Netlify by drag and drop.

## Adapt it to a new process (10 minutes)

1. Open `index.html`, find the `FLOWS` object
2. Copy the `calfresh` flow, rename it
3. Rewrite the questions. Rules: one question per screen, plain words, and every question gets a `why` line telling the person why you are asking
4. Put the real eligibility math in the `logic` node
5. List the real paperwork it replaces in `paperwork`, that is the left rail

Two flows are included as working examples: CalFresh eligibility and SF small business registration.

## Automation half

`automation/fill_form.js` is a Playwright stub. It takes the answers payload (printed at the end of every flow) and prefills the target form. Edit the `TARGET` map, nothing else. It never clicks submit, by design.

## Why this shape wins in a 3-hour build

- Content people can add whole flows without touching logic, so non-developers on the team have real work
- The engine is 80 lines, everything else is the flow definitions
- Demo is instant, open the file, answer 4 questions, show the prefill payload
