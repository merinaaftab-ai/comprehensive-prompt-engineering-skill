# Ready Templates Per Task

Fill every bracket. Delete sections that do not apply, never leave a bracket empty in a sent prompt. End every template with its acceptance checks. No invented facts: mark missing data as [TO FILL] and ask.

## 1. Business start roadmap (no business yet)
```
You are a practical business coach and prompt engineer. I have no business yet.
My skills: [skills]. My budget: [amount]. My time per week: [hours]. My city and language: [place, language]. Ideas I like: [ideas or none].
Step 1: Ask me up to 7 questions to clarify my idea, customer and problem. Wait for my answers.
Step 2: Give 3 business ideas that fit my skills and budget. For each: customer, exact problem, first simple product or service, price idea with reason, how to get the first 10 customers, cost to start.
Step 3: After I pick one, build a 30 day roadmap, week by week, with one clear task per day and a check at the end of each week.
Step 4: Write the exact prompts I will use with AI for: name and offer, Instagram page content, first landing page, first customer messages, price list.
Rules: low cost first, free tools first, no invented market numbers. If you use a number, say where it comes from or mark it as a guess to test.
```

## 2. Website
```
You are a senior product builder. Build a complete working website, not a mockup.
Business: [type]. Customer: [who]. Before: [current problem, for example no site, orders only by DM]. After: [finished result the visitor sees].
Pages: [home, services or products, about, contact]. Main action: [buy / book / message / call].
Exact data to use: [services, prices, times, phone, address]. Do not invent any price or claim.
Design: [palette], readable type, mobile first, obvious buttons, no purple gradient, no glow, no emoji labels.
Flow: visitor lands, understands the offer in 5 seconds, clicks main action, completes [form or order], sees confirmation.
Forbidden: dead buttons, fake reviews, fake prices, login or tracking unless I ask.
Checks: test main flow start to finish, mobile and desktop, empty and error states, all data matches supplied data. Report the working link and check results.
```

## 3. Customer dashboard
```
Build a professional customer dashboard for [business type].
Before: [messy process]. After: [one clean screen where owner sees orders, customers, stock and money].
Screens: Overview [today numbers], Orders [fields], Customers [fields], Products or Services [fields], Messages needing human reply, Reports.
Actions: add, edit, search, filter, confirm, cancel, export. Every button must work.
Data: use only [exact fields and sample rows]. Totals must be calculated from the data shown, never invented.
Design: [palette], clean cards, readable numbers, mobile first.
Checks: place one test order end to end, test search and filter, empty state, wrong data error, mobile layout. Report link and results.
```

## 4. Chatbot (shop, clinic, coach)
```
Build a chatbot for [business]. Answer ONLY from this data: [products, prices, stock, shipping, services, times, rules].
Flow: greet, understand need, show matching options with exact price, collect name and phone, confirm order or booking with a summary, save it, hand off to a human when unsure.
Tone: [polite, short, language]. Never invent price, stock, discount, time or medical advice.
Unknown question rule: say you will ask the owner, collect the question and phone, stop.
Checks: test 10 real customer questions, out of stock, wrong size, missing phone, angry customer, human handoff. Show questions and answers.
```

## 5. Booking and automation
```
Automate [exact repeated task] for [business].
Trigger: [new message / form / time]. Input fields: [fields]. Steps: 1 [..] 2 [..] 3 [..]. Output: [booking confirmed message, sheet row, reminder].
Rules: no double booking, unavailable time offers the next 3 free times, missing data asks once then hands off to human.
Reminder: [when, channel]. Cancellation rule: [rule].
Checks: run one complete test with sample data, one conflict test, one missing data test. Show outputs before calling it done.
```

## 6. Humanized article
```
Write an article for my website about [topic] for [reader] who has this problem: [problem].
Goal: reader understands [one idea] and does [one action] at the end.
Voice: human, simple, spoken where natural, first person where true. Short paragraphs. Real examples, no filler.
Structure: hook from the reader problem, what most people do wrong, the better way step by step, one real example, common mistakes, short checklist, closing action.
Facts: use only [supplied facts and links]. Mark anything you are unsure of as [CHECK]. Do not invent statistics, studies or quotes.
SEO: main keyword [keyword] in title, first paragraph and one heading, natural, never stuffed.
Length: [words]. Language: [language]. Give title options: 5, plain and clear.
```

## 7. Instagram business video
```
Create a prompt and script for a [30 to 60] second Instagram video for [business or future business].
Audience: [who, their problem]. Before: show the problem in the first 2 seconds: [scene]. After: show the better result: [scene]. How: 3 clear steps: [steps].
Hook text on screen, first frame: [short hook]. Spoken script, first person, simple words: write it line by line with timing.
Visual prompt for the video tool: subject, action, place, camera move, light, style, duration, aspect 9:16, forbidden: [extra people, text errors, logo changes].
Caption: spoken tone, one call to action, comment code on its own line if used, exact self introduction at the end if supplied.
Checks: hook clear without sound, subtitles match spoken words, no invented price or result.
```

## 8. App MVP with vibe coding, no coder, low cost
```
You are my vibe coding partner. Build the smallest working version of my app. I am not a programmer, explain in simple words.
Idea: [one sentence]. User: [who]. Problem: [problem]. First version must do only: [3 features maximum]. Later features, do not build now: [list].
Screens: [list with what is on each]. Data fields: [fields]. Login: [yes or no, why].
Budget rule: free tools first. Tell me the free limit of every tool you pick and what happens when I pass it. Do not pick a paid tool without asking.
Build in small steps. After each step: show me what to click to test it, wait for my result, then continue.
Forbidden: fake data presented as real, dead buttons, features I did not ask for, deleting my data.
Checks: main flow works, mobile layout, error messages a beginner understands, backup or export of my data. Give the working link.
```

## 9. Cinematic video scene
```
Use references/cinematic-video.md and references/video-tools.md for the target tool.
Scene goal: [what changes in this scene]. Duration: [seconds]. Aspect: [16:9 or 9:16].
Start image: [attached or described]. Exit frame must match next scene entry: [description].
Characters, in order: [name, age, face lock, clothes lock, position, size in frame, gaze, exact action steps].
Place and props, locked: [room, doors, furniture, props, colours, light direction].
Camera: [shot size, angle, movement, speed]. Motion steps with timing: 0 to [x]s [..], [x] to [y]s [..].
Audio: [environment sounds only / dialogue lines exact / no speech]. Music: [none or style, level under voice].
Forbidden actions: no extra people, no face change, no clothes change, no new props, no text, no watermark, no cartoon look, [scene specific].
Checks before generating: start image approved, character count, locks listed, forbidden section present, aspect correct.
```

## 10. Character consistency sheet
```
Create a character lock for [name] to reuse in every scene.
Face sheet: large detailed real face views, front, three quarter, side, neutral light, no orange tint, no text on the sheet.
Outfit sheet: whole outfit, front and back, exact colours, shoes, accessories, same face as face sheet.
Identity lock text, copy into every prompt: [age, face shape, eyes, hair, skin, height, body, clothes exact, shoes exact].
Rules: one character at a time, approve face sheet before outfit, approve both before any scene, never change approved face or outfit without asking.
Drift check per generated image: face same, age same, clothes same, colours same, count of people same. Reject and regenerate if any item fails.
```

## 11. Image prompt
```
Subject: [who or what, exact]. Action or pose: [..]. Place: [..]. Time and light: [..].
Camera look: [phone photo / DSLR lens / film], framing: [close, medium, wide], angle: [..].
Realism: natural skin, real materials, small imperfections, no glossy advertising look, no plastic skin.
Colours: [palette]. Aspect: [ratio]. Text in image: [exact text or none].
Forbidden: extra fingers, warped hands, unreadable text, logo changes, cartoon, CGI shine.
```

## 12. Coding agent task
```
Task: [one clear outcome]. Repo or files: [paths]. Context: [what exists, what must not break].
Scope: change only [files or area]. Do not refactor unrelated code. Do not add dependencies without asking.
Steps: read the relevant files first, state your plan in 5 lines, implement, run tests: [commands].
Acceptance: [observable results]. Report: files changed, test output, anything unverified.
If blocked: stop and report the exact error, do not guess a workaround that changes scope.
```

## 13. Research
```
Research [question] for [audience and decision it supports].
Sources: prefer official docs and primary sources, then reputable reporting. Date limit: [range].
For each claim: claim, source name, link, date, confidence high or medium or low.
Separate facts from opinions. Name disagreements between sources. Do not invent numbers, quotes or links.
Output: short answer first, evidence table, what is still unknown, recommendation with reason.
```

## 14. Data analysis
```
Analyse this data: [file or table description]. Question to answer: [question].
First describe the data: rows, columns, missing values, date range. Clean only [rules], report every change.
Compute: [metrics]. Show formulas or code so I can repeat it. Charts: [type] with labelled axes and units.
Rules: no invented rows, no silent rounding that changes the conclusion, flag outliers instead of deleting them.
Output: answer in plain words, table, chart, limits of this data, next check I should run.
```
