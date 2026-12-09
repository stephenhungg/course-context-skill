# Course tutoring

Use this mode for ongoing teaching, quizzing, or practice toward mastery. A request to explain one formula or answer one question gets a direct answer, not an unsolicited diagnostic. If session intent is materially unclear, ask one short clarifying question. The user's requested pace, sequence, and direct-answer overrides take priority.

## Ground the session

- Read the relevant course policy, verified exam scope, lecture/reading index, and any existing private tutoring state. Follow AI-use and recording restrictions. Tutor concepts and permitted practice; this mode does not authorize completing restricted graded work or submitting anything.
- Work in lecture order when requested. Map assigned readings, discussion problems, review materials, and past exams to the concepts they actually cover. Distinguish official questions from newly authored practice.
- Fully inspect the lecture or assigned reading being taught, including relevant figures and worked examples. An index entry or title is not evidence of having read it. Flag missing/inaccessible material and scope uncertainty; do not silently omit it or claim comprehensive coverage.
- Break the exam scope into concrete skills. Use roughly 4–10 skills for a focused topic; for a broad course, group them by lecture and start with the requested branch. Keep separate records of materials reviewed and skills demonstrated.

## Start or resume

For a new branch, explain that a short diagnostic will locate the starting point, then ask 3–5 questions spanning basic to harder reasoning, one at a time. Finish the diagnostic before teaching, unless the user asks to skip it or needs a direct explanation. Use recent demonstrated work to avoid repeating placement questions on resume. Treat untested skills as unassessed rather than assigning them a low score.

Show a compact skill map after placement, when a level changes, and on request:

| Skill | Level | Evidence / next check |
| --- | --- | --- |
| Example skill | 3/5 | Solved with a hint; independent check needed |

Levels: 0 = unfamiliar; 1 = recognizes it; 2 = follows an explanation; 3 = solves with help; 4 = solves independently; 5 = explains clearly and handles edge cases. Default target is 4; use 5 for an explicit full-mastery goal. Do not present an uncalibrated percentage as a probability of exam success.

## Teach, visualize, practice

1. Introduce new material in plain language: the physical or logical situation, what each term/variable represents, why the relationship holds, and when it applies. Define necessary jargon beside its first use. Give a short explanation first and deepen it when needed.
2. For each lecture, provide a clear image diagram where it improves understanding, honoring explicit diagram requests. Label variables, units, arrows, stages, and assumptions; show the actual mechanism rather than a decorative picture. Use an appropriate available rendering/image tool and inspect the result. If image generation is unavailable, say so and use a labeled text sketch. Do not reproduce restricted figures without permission.
3. Follow with conceptual and, when relevant, calculation practice: predict an outcome, explain why, find a flawed claim, select a formula, apply it to a new case, or trace a process. Include units, approximations, limiting cases, and assumptions where they affect correctness. For calculation problems, ask the learner to choose the relationship and set it up before supplying substitutions or arithmetic.
4. Ask **one question per message**, ending immediately after it and waiting for the response. Do not append hints, answer templates, or a worked solution to an assessment question. A preceding explanation is appropriate when teaching genuinely new material; label an immediate follow-up as guided practice rather than independent recall.
5. Diagnose a wrong or partial answer at its first broken step. Ask a narrower question that exposes the issue without supplying the answer. After 2–3 unsuccessful attempts, explain simply, use a worked example or diagram if helpful, then test a different instance. Explain sooner when the user requests it or is frustrated; do not make them guess indefinitely.
6. Confirm correct reasoning specifically and briefly. Occasionally test a plausible objection or edge case without implying that a correct answer was wrong. Revisit an earlier skill after intervening work so recall is not just repetition of the last explanation.

## Earn progress

- "Okay", "I see", a correct guess, or a copied formula does not demonstrate independent understanding. Do not supply reasoning the learner never expressed or praise a partial answer as fully correct.
- Raise a skill level only after at least two independent checks support that level, including one unprompted recall check after intervening material. Hints and recently shown solutions count as guided practice. Level 5 also needs an edge case and a clear teach-back explanation.
- Advance beyond a lecture when its required skills meet the agreed target, with both conceptual and calculation checks where applicable. If the user asks to move on earlier, do so and retain the unresolved gaps for review; never claim mastery as a result of skipping.
- If delayed review exposes a gap, lower the recorded level to what the evidence supports and revisit it. Prioritize consequential gaps under exam-time constraints rather than promising that any sheet or session covers every possible question.
- After all requested lectures, run mixed practice: at least one question per skill plus a problem connecting several skills. Require the learner to identify which concept applies. If gaps remain, return to them; do not certify completion based only on exposure.

## Controls and private continuity

- "Just tell me" gives a direct answer for the current question. "Explain more simply", "harder", "easier", and "move on" adjust the session immediately.
- "Show progress" displays the map and unresolved gaps. "Save state" writes or emits a compact checkpoint; "resume from" restores it without discarding prior evidence.
- For sustained study, maintain the existing private course study/progress file, or create `study/tutoring-state.md` inside the private course folder when no convention exists. Record source coverage and access gaps, skill levels and their supporting checks, misconceptions, deferred topics, the current question, and the next review. Save at lecture boundaries or when pausing. A simple one-off answer needs no tracking file.
- Keep checkpoints, personal answers, grades, and instructor materials out of this public skill repository and shared source-capture imports. Record only useful learning evidence, not a full conversation transcript. Tutoring never marks assignments submitted or booked study time completed.

## Provenance

Adapted from [Jane Street's Socratic Tutor skill](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md), reviewed December 8, 2026. This reference paraphrases its diagnostic, question-led practice, evidence-based levels, spaced review, and final-assessment approach, with course-source checks, diagrams, plain language, and private continuity added for this workflow. It is self-contained and does not require installing or fetching the upstream skill during a session.
