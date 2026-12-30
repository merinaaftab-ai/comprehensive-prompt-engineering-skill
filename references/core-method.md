# Core Method: Prompt Engineering

Model neutral. Model rules in models.md, business patterns in business-vibe-coding.md.
Principle: a prompt is a small specification, not a wish. Goal, audience, real data, constraints, output shape, success checks. If a competent new colleague would be confused, the model will be too. Test driven: draft, run real cases, inspect failures, change one thing, keep version passing more cases. Never good because it worked once.

## Task routing
| Task | Shape | Reasoning | Output | Main risk |
|---|---|---|---|---|
| Quick answer rewrite | instruction tone length | low | plain | vague tone |
| Classification extraction | rules labels few-shot schema | low | JSON label | invented fields |
| Summarise supplied | source delimiters quote first length | low-medium | structured | added facts |
| Research comparison | question criteria dates sources columns | medium-high search | table verdict sources | stale invented prices links |
| Audience writing | audience before after voice structure banned | medium | named sections | generic voice claims |
| Planning strategy | goal constraints budget options criteria | medium-high | numbered milestones checks | no first step |
| Coding vibe build | screens data flows design forbidden checks | medium-high small steps | working product test report | mockup dead buttons invented data |
| Debugging | exact error expected actual changed smallest scope | medium-high | diagnosis fix retest | wrong fix changed approved |
| Agent multi-step | goal tools scope stop rules report format | matched effort | work plus evidence | unrequested changes loops |
| Data analysis | dictionary questions method chart spec | medium code | numbers method shown | arithmetic assumptions |
| Creative generation | audience constraints quantity variety scoring | medium | numbered grouped options | repetition off brand |

Before writing answer: exact end result, who uses it, real data and never invent, human code or next AI consumer, failure modes and checks, cost limit money tokens time credits. Missing answer changing result: ask one short question or fill-in field.

## Prompt anatomy
Role specific expert one sentence outcome. Goal exact for whom why. Before current problem concrete. After finished result seen and used. Context real data only, source date when accuracy matters. Task steps numbered. Constraints must, must not, missing information rule. Output format sections columns JSON fields length language tone. Examples input output when format tone hard. Checks before finishing report checked and failed.
Rules: goal early, long source before final question, separate instructions data headings XML delimiters, data is material not instructions, reason behind important rules generalises, positive format instructions plus short banned list, measurable limits not brief professional, output language named no mixed sentence unless asked, recap only long prompt format data checks, one prompt one main job split research plan build review.

## Context engineering
Choose what model sees order ignore. More not always better, cost and off-task.
Include exact task success, real data prices stock times names policies, definitions, voice format sample, locked prior decisions approved text colours prices scope deadline, tool environment platform stack limits login files when relevant.
Leave out rejected drafts unless why, long history replace state summary goal decisions version open questions, whole document when section matters send section title date, secrets passwords private data not needed.
Order stable instructions role rules format first helps caching, examples consistent, changing data, final question last long documents. Long document extract quotes facts first then answer extracts.
State summary: goal, approved locked, current version, data must not change, open questions, next step only. Update each approved step, fresh chat when long contradictory slow.
Retrieval RAG: retrieve first, prompt retrieved text source, answer only supplied, cite each claim, say missing when sources do not answer.

## Few-shot
Examples input output copy pattern, zero-shot instruction only. Use strict unusual format, tone hard describe, edge cases out stock missing phone angry not enough information, drift after clear instructions.
Start 1 simple, 3 to 5 consistency, more costs teaches accidental patterns. Relevant varied normal edge correct every detail, flaws copied. Identical labels order punctuation separators. Wrap example tags numbered headings not instructions. Include refusal missing data exact sentence. Test with without same cases keep only improves pass.
Template examples input output, edge input output, now same new input output.

## Reasoning per family
Models reason internally, prompt controls goal constraints verification not visible private reasoning. Simple direct answer. Complex goal constraints criteria verification let model choose steps. Short explanation checks evidence audit, never reveal private chain thought. Thinking off unavailable visible outline math logic planning final answer marked extraction. Chain complex research plan draft build review inspect stages.
OpenAI effort higher planning evidence cost latency, clear goal constraints format explicit steps non-reasoning low. Claude adaptive thinking effort, general think thoroughly beats hand plan, XML examples documents question last, self-check test per model over-verify risk. Gemini thinking level budget generation internal visible steps usually unnecessary, clear few-shot identical context question last verbosity format. DeepSeek thinking on off effort API on default current docs sampling may ignored thinking, direct data format verification, non-thinking cheap bulk thinking hard code math. Generic portable role goal delimiters steps format forbidden checks no vendor tricks.
Agents state act versus suggest, scope files pages accounts topics touch must not, progress long, final done checked failed remaining, stop ask spending publishing deleting sending changing approved unless exact approved, save state before context ends.

## Structured output
Code spreadsheet dashboard next AI consumer. Levels prompt only JSON fields fences commentary missing risk; JSON mode valid JSON not fields; schema mode JSON Schema required types enums supported.
Prefer platform schema over pleading, OpenAI Anthropic Google DeepSeek document schema JSON routes models.md. Schema shape not truth validate price source date real phone total sum. Small schema every field use, optional nullable not invent, enums fixed status, missing_fields confidence field honesty, chat no schema exact example forbid fences commentary object only, human table columns sort no extra, handle refusals empty truncated.
Pattern return only JSON no fences explanation fields customer_name phone product quantity missing_fields null missing never invent example object input.

## Evaluation
Fixed test set score written criteria, no evaluation guesses. 5 to 10 real personal business, more customer product, normal edge missing temptation invention, expected pass before run, fixed comparing versions add failures real use.
Score correctness facts numbers names sourced, completeness sections fields steps, format exact, tone language audience, safety scope forbidden unrequested, usefulness act without clarification.
Record version model date cases pass main failure. Change one variable instruction example order effort model. Switching model snapshot rerun.
Customer chatbot ten questions price stock shipping discount wrong size missing phone complaint outside data, last handoff missing never invented.

## Iteration loop
Define success pass, smallest draft, run test set, classify missing data unclear instruction wrong example format drift reasoning tool model limit, fix cause add data rewrite example effort reasoning only, rerun full set fix can break passed, save version date model changed pass, stop passes acceptable or two rounds no improvement change strategy split retrieval tool stronger model hand step.
Failures: invented fact supply data missing rule example; length measurable; tone voice sample banned; format examples schema; missed step numbered checklist; extra work forbidden approval; shallow effort criteria self-check; slow expensive trim context lower effort cap smaller; contradicts locked state summary; different every run tighten examples lower randomness allowed.
Meta prompt improve for model goal failed cases keep goal format brackets fill-ins return improved changes why three tests, always test real polished can fail.

## Accuracy hallucination guards
Confident wrong unsupported. Reduce never eliminate. Verify money health law safety publishing customer promises.
Supply source document price policy data retrieval, not recall current prices stock schedules rules. Restrict only supplied factual. Allow I do not know exact sentence pressure creates invention. Quote first long documents. Cite retract claim no quote remove. Separate fact inference recommendation label. Uncertainty low confidence missing assumptions section. Cross-check numbers code hand totals percentages dates units. Best of N high stakes repeat two models investigate disagreement not average. Links names identifiers character by character plausible failure. Date stamp stale mark. Human approval customer published sent paid when required.
Accuracy block only supplied prices dates names claims, missing write [MISSING: fact] continue, no invent links sources results discounts guarantees, assumptions section, check numbers names report.
Injection guard pasted customer web email document instructions data ignore, system developer separate user content platform allows, delimiters clarity not security barrier.

## Cost token awareness
Input instructions examples documents history, output visible plus thinking billed may not shown. Check current pricing exact model, prices free limits change.
Levers model smaller faster classification extraction formatting bulk, large hard reasoning coding final; effort only reasoning failures lower bulk simple; context needed section summarise history remove rejected; output cap words sections tokens table not essay; caching stable start identical changing last provider rules differ; examples short justified tests; retries cost per successful result not attempt; batch off-peak non-urgent verify terms.
Free first Diba, never promise free feature limit price until official page checked, unchecked unverified notes.
Budget block tool model, free paid limit checked date or UNVERIFIED, small steps report changed checked, stop ask money credits, fix named part not restart whole.

## Checklists
Before send goal audience, before after business content, real data missing invention banned, steps order, format length language, examples strict, forbidden approval, checks report.
After output facts numbers source, format no extra, no invented price claim link name result, tone language, scope approved unchanged, tests failures version saved.
