# Speaker guide — Claude for biomedical research

Biogipuzkoa, 29 October 2026 · Oct 22, 2026 · @David De Sancho

## How to use this guide

The talk has one thesis: **the tool does not determine the outcome; the expertise behind it does.** Every slide either supports it, qualifies it, or turns it into practice. For each slide below, the first line in bold is the message the audience must leave with; the rest is what to stress and what you can drop if time is short. Timings add up to about 63 minutes, leaving roughly 7 minutes of slack before the 10 minutes of discussion; Block 1 is where you will overrun, so watch the clock: you should finish the GDPR slide about 32 minutes in.

## Opening (about 6 min)

### 1 · Title

**No content; just establish who you are and thank them.** Keep it under 30 seconds. A light touch about why you, a simulator, are speaking at a health research institute works well here, but save the substance for the next slide.

### 2 · Why a biophysicist is talking to you about AI (1.5 min)

**I am a practising scientist reporting from use, not a salesman.** This slide earns your credibility for the next hour, so it must be concrete: one thing Claude does for you every week, one time it impressed you, one time it was subtly wrong. The third example matters most; it is the seed you will harvest on the caveats slide and in the closing caution. Avoid general enthusiasm; specifics persuade scientists.

### 3 · A qualitative shift in research practice (2 min)

**AI rewards expertise rather than replacing it, because only an expert can tell where it fails.** Explain "jagged frontier" in one sentence: capability is spiky, not ordered by how hard a task feels to us. Then make the consequence explicit: when execution becomes cheap, the scarce resource is judgement. Read the bottom line slowly; it is the thesis of the talk and you will return to it at the end.

### 4 · Who is in the room, and how this talk runs (2 min)

**Calibrate the room and tell people which parts are for them.** Run the show of hands genuinely and react to the answers; if few people code, say so and reassure them that Block 2 needs no coding to follow. Let the DPO question get its laugh, then say you will come back to it. The roadmap is a promise: Block 1 for everyone, Block 2 for watchers, Block 3 as a worked example.

## Block 1 · AI assistants, gently (about 27 min)

The through-line of this block: fluency is not accuracy, and everything practical (checking citations, prompting well, protecting data) follows from that one fact.

### 5 · Divider

**This part needs nothing installed.** Say it explicitly so the non-coders relax.

### 6 · What is a large language model? (2 min)

**It produces plausible text, not verified text.** This is the causal root of the whole talk: the model is trained to sound helpful, so when it lacks information it fills the gap rather than saying so. The three terms are vocabulary, not content; define them quickly. Land the "well-read colleague who never says I don't know" line, because the audience will remember the image.

### 7 · From chatbot to agent (1 min)

**The model is the same in all three boxes; what changes is what it is allowed to do.** Walk the three example prompts left to right so the escalation is felt. Close with the trade-off, more autonomy means more useful work and more ways to go wrong, and say that Block 2 is entirely about the right-hand box.

### 8 · The Claude app in four parts (3 min)

**The app is more than a chat box; Projects are the feature most people miss.** Do not read the four cards. Spend your time on the tip: one Project per manuscript, with the protocol and reviewers' comments uploaded once. That single habit changes the quality of answers more than any prompt trick. Avoid prices.

### 9 · Citations are claims, not proof (2 min)

**Never cite a reference you have not opened.** Distinguish search (the model looks things up) from memory (the model reconstructs plausible references). Describe what a fabricated citation looks like: real-sounding authors, a real journal, a plausible year, a DOI that leads nowhere or to a different paper. Then offer the remedy: the PubMed connector searches the actual index.

### 10 · A connector gives data; a skill gives a procedure (2 min)

**Connectors give access; skills give method.** That one-sentence distinction is what they need to retain; the lists of connectors are illustrative. Plant the privacy point here: a connector sees everything that account can see. Mention that Block 3 is a library of skills, so the idea will return.

### 11 · Two agents without a terminal (3.5 min)

**Agents are already available to non-programmers, and they act with whatever access you grant.** For Cowork, the evidence-table example is the hook for a clinical audience. For Claude Science, the point worth stressing is provenance: every figure keeps the code and environment that produced it, which is exactly what reviewers and auditors ask for. End on the dark band: connect only the folder you need. Keep the ColabFold caveat in your pocket for slide 16 or for Q&A.

### 12 · Brief it like a new research assistant (2.5 min)

**Good prompting is good delegation.** The audience already knows how to brief a new student; the eight habits are just that. Spend most of the time on the two highlighted cards: inviting questions and asking for uncertainty are the habits that counteract silent gap-filling, the failure mode from slide 6. Mention that a worked before/after example exists in backup.

### 13 · Where it helps and where it fails (2.5 min)

**The dangerous error is the subtle one, not the obvious one.** The two columns are quick; the dark band is the point. Give a concrete example: a dose converted with the wrong unit, or a t-test where a mixed model was needed. If your personal "subtly wrong" story from slide 2 fits, retell it here. Close with the bottom line: Claude drafts, you validate, and no clinical decision rests on its word.

### 14 · Where does your data go? (3 min)

**The account type, not the tool, decides what happens to your data.** Do not walk the whole table; contrast the two columns on training and contract, which are what matter for a research institute. Finish with the action item and ask people to do it tonight: open Settings, then Privacy, and decide deliberately.

### 15 · Identifiable patient data never goes into a personal account (3 min)

**There is a red line, and it is not the researcher's call where the rest of the line sits.** Read the headline and pause. Then the three facts: health data is special category, pseudonymised data is still personal, and the DPO and ethics committee decide. Say clearly that you are not giving legal advice; the point is who to ask, not the answer.

### 16 · What can I upload? A rule of thumb (2 min)

**Classify the data before you upload it, and remember that tools send data onward too.** The traffic light gives them a heuristic they can apply on Monday. The ColabFold example shows that even a public-sounding task can transmit sequences to a third party. End with the bridge into Block 2: build on synthetic data, run on real data in the approved environment.

## Block 2 · Agentic coding (about 14 min)

The through-line: an agent closes the loop you used to close yourself, so the questions shift from "how do I write this" to "what do I let it do, and how do I check it".

### 17 · Divider

**You do not need to code to follow this.** Repeat the promise from the roadmap; some people will mentally switch off otherwise.

### 18 · What changes when the model can act (2 min)

**An agent runs, sees the result and tries again on its own; that is both its power and its risk.** Trace the loop with your hand: plan, act, observe, back to plan. Contrast with a chatbot, which hands you a script that you must run and debug. Then the risk column, ending on the line that matters most for scientists: "it ran" is not "it is right".

### 19 · A research assistant at your keyboard (3 min)

**Claude Code is not only for software engineers; it is for anyone who writes analysis scripts.** The left side is the definition; the "is not" card is where you win the room, so stress figures, data cleaning and pipelines. On the right, do not list every surface; say that the desktop app means no terminal is needed, and give the privacy warning about cloud sessions plainly.

### 20 · Guidance versus enforcement (3.5 min)

**Writing a rule in CLAUDE.md does not enforce it; a permission rule does.** This is the most important technical distinction in the block. Show the CLAUDE.md example as a standing brief, the same idea as a Project's instructions. Then explain that the permission modes are how much you delegate, from Manual to Bypass. End with the concrete advice: near personal data, use Manual or Plan and add deny rules for the data folders.

### 21 · Encode a procedure once (2 min)

**A skill turns tacit lab know-how into something explicit, reviewable and shared.** Read the qPCR example as a protocol, not as code: check the reference gene, flag outlying replicates, ask before excluding. Point out that the validation steps are written in. Say that the example is illustrative, chosen because many of them run qPCR.

### 22 · A second pair of eyes, and a way to share (3 min)

**A reviewer who did not write the code does not share the author's assumptions.** The stats-reviewer subagent is the example that sticks with a biomedical audience; spend your time on it. Plugins need only one sentence: a bundle of skills and helpers that a lab or institute can distribute, which is exactly what Block 3 shows.

## Block 3 · How my lab works (about 12 min)

The through-line: everything in Blocks 1 and 2 becomes useful only when a group writes down its standards and shares them. This is the most personal block, so speak from experience: what you tried, what broke, what you changed.

### 23 · Divider

**Watch the structure, not the chemistry.** Say this line explicitly. The audience does not need to understand GROMACS or metadynamics; they need to see a pattern they can copy.

### 24 · Our setup at a glance (1.5 min)

**Four configuration files shape every session, on every machine.** Point to the top row (standards, skills, memory, permissions), then the bottom row (where it runs). Stress the dashed HPC box: Claude never runs on the cluster; it only writes the job scripts. That reassures anyone worried about agents loose on shared infrastructure.

### 25 · Correctness over speed (2.5 min)

**These six rules are the most transferable thing in the talk; any group could adopt them tomorrow.** Read the headline and the sentence beneath it slowly. Then pick two or three rules and tell the story behind them; if a rule was added after something went wrong, say what went wrong. This is where the opening thesis becomes practice.

### 26 · Our skills, and what yours might be (2 min)

**Each skill encodes a protocol we already trusted, with its checks and known failure modes.** Do not explain the MD skills. Gesture at the left columns, then invite the room to read the right-hand column and think of their own equivalents. If time allows, say what makes a skill good: description first, validation written in, start small.

### 27 · A lab notebook the agent keeps for us (1.5 min)

**The agent can keep the research record, in plain files people can read.** Walk the daily rhythm once, left to right. The notebook entry is the point for a biomedical audience, who live with lab-notebook and audit requirements. A short personal anecdote about how this changed your own record-keeping would work well here.

### 28 · Getting skills onto every machine (2.5 min)

**Sharing configuration is a real engineering problem, and we have not fully solved it.** Being candid here helps credibility: the current git-and-script approach breaks in specific ways. Present the marketplace as the likely fix, with its costs, and land on the hybrid recommendation. Keep it brief; this is the most technical slide for this audience.

### 29 · What this could look like at Biogipuzkoa (1.5 min, plus discussion)

**An institute could do this in four modest steps, starting with the DPO.** This is the slide most likely to start a real conversation, so slow down. Point to biog-data-guard as the concrete answer to the privacy section: a hook that blocks reads of personal-data folders, enforcement rather than instruction. Frame the four steps as a proposal, not a prescription.

## Closing, Q&A and backup (about 3 min + 10 min discussion)

### 30 · What you can do starting Monday (1.5 min)

**Start with tasks you already know how to do, so you can judge the output.** The two lists are a checklist people may photograph; do not read them. Spend the time on the bottom line, which connects back to the jagged frontier: you can only see the frontier in a domain where you are already the expert.

### 31 · A caution before you start (1.5 min)

**The risk is not spectacular failure but quiet success that stops you learning.** This is the emotional close, so slow down and lower your voice. Say the line about transcribing an AI rather than doing research; it is aimed especially at the students and postdocs in the room. Only cite the "cognitive surrender" figure if you have pinned down the primary source; otherwise describe the finding qualitatively. Finish by restating the thesis from slide 3.

### 32 · Questions? (10 min)

**Leave this slide up and let the room lead.** Have short answers ready for the likely questions. GDPR: it depends on account type and institutional contract, so ask the DPO. Cost: roughly the price of a journal subscription per month for an individual; the Team plan for research labs is cheaper per seat and comes with commercial terms. Will it replace bioinformaticians: it shifts their work towards review and standards (refer back to Block 3). Which model: avoid version specifics, they change monthly.

### 33 · Backup: a prompt, before and after

**Show only if prompting comes up.** The one takeaway is the highlighted instruction: ask for the sentence in the paper that supports each number. It is a cheap, effective guard against fabricated figures, and worth remembering beyond this slide.
