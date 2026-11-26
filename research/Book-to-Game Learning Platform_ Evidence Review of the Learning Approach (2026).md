# Book-to-Game Learning Platform: Evidence Review of the Learning Approach (2026)

The core loop of explicit instruction, retrieval practice with production, feedback, spacing, worked examples that fade, and mastery gating is one of the best-supported designs in learning science. Most of it generalizes across subjects. Three parts need changing because the evidence says they break down or are unproven: uniform interleaving, which reverses for vocabulary-type material; LLM grading of explanations, which is only moderately reliable and less reliable still in Indonesian; and a course-level quality gate built on uncontrolled pre/post gains, which cannot tell learning apart from test familiarity. The game and social layer is the weakest-evidenced part of the design. Treat it as a motivation wrapper to be tested, not as a source of learning.

## TL;DR

- **Keep the cognitive core and make it material-sensitive.** Retrieval practice (g = 0.61 across 272 effect sizes and 15,427 participants), spacing, elaborated feedback (g = 0.49), worked examples (g = 0.48 in math) and self-explanation (g = 0.55) all rest on meta-analytic support. Interleaving is the exception that must be made conditional. It helps confusable categories and problem types (g = 0.67 for paintings, 0.34 for math) but hurts word lists (g = −0.39).
- **Treat AI-generated items and LLM grading as drafts to be validated, not ground truth.** In one independent study (Grévisse, Pavlou & Schneider, SN Computer Science, 2024), 55 of 150 LLM-written items (37%) had at least one item-writing flaw. LLM–human agreement on short answers is moderate in many studies (QWK roughly 0.55–0.65) and falls on higher-order answers. Evidence for Indonesian and Arabic is thin and mixed. Use LLM rubric grading for feedback only, and gate any progression use on local calibration.
- **Fix the measurement model before scaling.** An uncontrolled pretest → 7/28-day gain cannot judge whether a course "works". Use within-learner held-out-skill controls or randomized comparisons, judge on delayed outcomes, and plan for roughly 400 learners per arm to detect d = 0.2. Team competition shows a smaller, less certain benefit than solo practice in the main games meta-analysis, so keep a strong solo path and make team scores depend on individual mastery.

## Key Findings

### Summary table: principle | key evidence | where it holds / fails | strength

| Principle | Key evidence (effect sizes) | Where it holds / fails | Strength |
|---|---|---|---|
| Retrieval practice | Adesope et al. 2017: g = 0.61 overall (118 articles, 272 ES, 15,427 participants); 0.51 vs restudy; 0.93 vs filler; classroom 0.67 vs lab 0.62; transfer 0.53. Rowland 2014: g = 0.50 (159 ES) vs restudy; feedback roughly doubles the benefit (g ≈ 0.73 with feedback) | Holds across ages, subjects and formats. Weaker vs strong active controls and for far transfer. Benefits shrink if retrieval mostly fails and no feedback follows | Strong |
| Production vs recognition | Adesope 2017: multiple-choice practice g = 0.70, mixed formats g = 0.80; no consistent advantage for free recall | Production is preferable for terms, inflection and procedures because it matches the test. MC/recognition is not "ineffective", and well-built MC with plausible distractors works | Moderate (format effects contested) |
| Spacing | Cepeda et al. 2008 (>1,350 learners): optimal gap ≈ 10–20% of the retention interval for delays of weeks, ≈ 5% at one year. Spaced vs massed retrieval: g ≈ 0.71 (39 ES, 11 studies; Latimier et al.) | Robust for verbal facts. Less studied for complex procedures and argumentation. Expanding vs uniform schedules matter much less than spacing per se | Strong |
| Interleaving | Brunmair & Richter 2019: g = 0.42 (59 studies, 238 ES, 158 samples). Paintings 0.67; math 0.34; expository text 0.21 (ns); words −0.39 | Helps when categories are similar between and varied within. Fails or reverses for word lists/vocabulary and expository text | Strong for visual/math categories; contested elsewhere |
| Feedback type/timing | Van der Kleij et al. 2015 (40 studies, 70 ES, computer-based): elaborated g = 0.49; correct answer 0.32; right/wrong only 0.05. EF stronger for higher-order outcomes; larger in math than in science, social science and languages; delayed timing associated with smaller effects | Right/wrong alone is near-useless. "Hint first, then explanation" is plausible but has no direct meta-analytic test | Moderate–strong (EF vs KR); weak for hint-first sequencing specifically |
| Worked examples + fading | Barbieri et al. 2023: g = 0.48 in math (RVE; ~43–55 RCTs). Adding self-explanation prompts to examples was associated with *smaller* effects; correct examples beat incorrect/mixed | Strong for novices on procedures. Expertise reversal: benefit drops and can reverse as prior knowledge rises, so fading must be adaptive | Strong (math); thinner outside math |
| Self-explanation | Bisra et al. 2018: g = 0.55 (64 reports, 69 ES, 5,917 participants; 95% CI 0.45–0.65); 0.67 vs no explanation, 0.35 vs instructional explanation | Holds across domains. Smaller when compared with giving a good explanation. May compete with worked examples in math (Barbieri) | Strong |
| Mastery learning | Mastery programs d = 0.52 across 103 studies (Kulik, Kulik & Bangert-Drowns 1990). Cognitive Tutor Algebra I (mastery-based) RCT: +0.21 SD in year 2, ~0 in year 1 (Pane et al. 2014) | Works when the mastery check is valid. The 85% cutoff itself is not evidence-based; effects depend on implementation maturity | Moderate–strong |
| Explicit instruction first | Self-explanation vs instructional-explanation contrasts and the worked-example literature both favour brief explicit guidance for novices | Holds for novices. Over-guidance hurts experts (expertise reversal) | Moderate |
| Knowledge-type matching (KLI) | Koedinger, Corbett & Perfetti 2012 is a theoretical framework. The interleaving moderators (Brunmair & Richter) and feedback-by-outcome-level results (Van der Kleij) are the best empirical support | Direct RCTs of "type-matched vs mismatched activity" are rare | Moderate (indirect) |
| AI-generated practice | VitalSource: 2.49M AG questions in 14,371 textbooks; FITB difficulty 61.4%, matching 80.3%; ~1–2 thumbs-down per 1,000 sessions. Independent LLM-MCQ studies: 37% of items flawed (Grévisse 2024); <20% passing all quality checks (L@S 2024) | Usable as formative practice. Learning-effect evidence is company-run and correlational | Moderate (quality); weak (causal learning effect) |
| LLM rubric grading | QWK 0.585–0.640 vs human (sustainability, 232 answers; Emirtekin 2026); QWK < 0.55 for GPT-4o/4.5 in medical SAQs (JMIR 2026); QWK ≈ 0 on essays in one study; QWK 0.83–0.95 with heavy context engineering in K-12 math/science | Acceptable for formative feedback on lower-order answers. Unreliable for high-stakes or higher-order judgments without calibration | Moderate, highly variable |
| Games (general) | Clark et al. 2016: g = 0.33 vs non-game instruction; augmented designs +0.34 (k = 20). Wouters et al. 2013: learning d = 0.29, retention d = 0.36, motivation d = 0.26 (ns) | Multi-session play beats single sessions. Design matters more than "being a game" | Moderate |
| Intrinsic integration | Habgood & Ainsworth 2011: intrinsic version beat extrinsic and control on post and delayed tests; children played it >7× longer | One game, one domain (division, ages 7–11, small n). Replication attempts are mixed | Weak–moderate |
| Kahoot-style quiz shells | Özdemir 2025 meta-analysis: achievement 0.772, retention 1.492, motivation 0.96, anxiety −0.338 | Mostly vs lecture without retrieval. Against equivalent non-game quizzes or clickers, learning differences are often not significant (Wang et al. 2016) | Weak for the shell itself |
| Team / cooperative competition | Clark 2016: single non-competitive g = 0.45 (k = 44); collaborative team competition 0.22 (k = 3, CI −0.32 to 0.76); single competitive −0.06 (k = 4). Sailer & Homner 2020: competition + collaboration especially effective for behavioral outcomes | Team competition beats individual competition. There is no evidence it beats solo practice | Weak (few studies) |
| Textbook/curriculum → adaptive practice | ASSISTments RCTs: g = 0.18 (Maine, 43–46 schools) and 0.10 one year post (North Carolina, 63 schools, 9,073 students). CTAI +0.21 (year 2) | Real but modest effects at scale. Implementation year and teacher use matter | Strong (math only) |

### 1. Do the techniques generalize?

**Retrieval practice generalizes best.** Adesope et al. (2017) pooled 272 effect sizes from 118 articles (15,427 participants) for an overall g = 0.61.\[1\] Effects were similar in classrooms (0.67) and labs (0.62), held across educational levels, and extended to transfer items (0.53 vs 0.63 for retention).\[2\]\[3\] Against the most realistic comparison, restudying, the effect is g = 0.51. Against filler or no activity it is 0.93, so be wary of vendor claims that use weak controls.\[1\] Rowland (2014) found g = 0.50 versus restudy and showed that corrective feedback roughly doubles the benefit.\[3\]\[4\] Your loop's feedback after every attempt is therefore essential, not optional.

**Production vs recognition is less settled than the design assumes.** Adesope found multiple-choice practice performed well (g = 0.70) and mixed formats best (g = 0.80).\[1\]\[3\] The strongest case for production is *transfer-appropriate processing*: when the target skill is producing a form (an inflected verb, a solved equation, a term on an exam), practice should require producing it. Your rule of "produce, not choose" is a defensible default for terms, transforms and procedures. It should not be dogma. Sorting and matching (recognition-like) are the right actions for concept discrimination, and VitalSource's data show recognition items are much easier (matching 80% vs fill-in-the-blank 61% first-attempt correct), which matters for early-stage motivation.\[5\]

**Spacing generalizes but needs the right gap.** Cepeda et al. (2008) taught facts to over 1,350 people. The optimal review gap was about 10–20% of the retention interval for delays of a few weeks, falling to about 5% at one year.\[6\] A meta-analysis of spaced vs massed *retrieval* found g ≈ 0.71 (39 effect sizes, 11 studies).\[4\] FSRS is a reasonable implementation for item-level scheduling. Note, though, that FSRS was built for flashcard-type recall. For procedures and explanations, a "card" is a skill with many surface variants, so schedule the *skill* and draw a fresh item each time.

**Interleaving does not generalize uniformly.** This is the most important "where it breaks" finding. Brunmair and Richter (2019) found g = 0.42 overall, with sharp differences by material: paintings 0.67, mathematical tasks 0.34, expository texts 0.21 (not significant), and words −0.39, meaning blocking was better.\[7\]\[8\] The interleaving benefit grows when categories are *similar to each other* and examples within a category are *varied*.\[9\] Classroom evidence for math is strong: in a preregistered cluster RCT with 7th graders across 54 mathematics classes (Rohrer, Dedrick, Hartwig & Cheung, 2020), interleaved students outscored blocked students 61% to 38% on a test a month later (d = 0.83). Implication: interleave confusable categories and problem types; do not interleave unrelated vocabulary or expository facts during initial learning.

**Feedback type matters more than timing.** Van der Kleij et al. (2015) analysed 40 studies (70 effect sizes) of computer-based feedback. Elaborated feedback reached g = 0.49, knowledge of the correct response 0.32, and right/wrong only 0.05. EF was particularly superior for higher-order outcomes.\[10\] Effects were larger in mathematics than in social sciences, science and languages, and delayed feedback timing was associated with smaller effects.\[10\]\[11\] There is no meta-analysis isolating "hint first, then explanation" against "immediate correct answer plus explanation". Intelligent-tutor practice supports graded hints, but the known risks are hint abuse (clicking through to the bottom-out answer) and time cost. Your sequence is reasonable, but it is an A/B test candidate, not a settled principle.

**Worked examples work, but fading must be adaptive.** Barbieri et al. (2023) found g = 0.48 in mathematics across randomized studies. Effects were medium whether examples were used for initial acquisition or for practice.\[12\]\[13\] Two surprises matter for your design. First, adding self-explanation prompts to worked examples was associated with a *negative* moderating effect. Second, correct-only examples beat incorrect or mixed examples.\[12\] The expertise-reversal effect means that learners who already know a procedure learn less from studying examples than from solving problems, so the pretest should let learners skip examples and fading should respond to performance, not a fixed schedule. Evidence outside math (science procedures, language rules) is thinner.

**Self-explanation is broad but not free.** Bisra et al. (2018) found g = 0.55 (69 effect sizes, 5,917 participants) across domains. The benefit was 0.67 against no explanation but only 0.35 against an instructional explanation.\[14\] Prompts add time and, per Barbieri, can compete with worked examples. Use them on concepts, processes and arguments, and sparingly on procedural math.

**Mastery learning works when the mastery test is valid.** Kulik, Kulik & Bangert-Drowns (1990) found an average effect of 0.52 SD across 103 studies of mastery programs. Cognitive Tutor Algebra I, a mastery-based tutor, produced +0.21 SD in year 2 of a large multi-state RCT and nothing in year 1 (Pane et al., 2014).\[15\] No study validates 85% specifically. What matters is that the mastery check uses fresh items per skill and is re-checked after a delay.

**Age and retention interval.** Retrieval effects appear across educational levels. Feedback effects were smaller in primary and high school than in higher education in Van der Kleij's sample.\[11\] Interleaving effects were larger for younger participants in Brunmair & Richter.\[16\] The clearest moderator is retention interval: short-delay tests overstate massed and blocked practice and understate spacing and interleaving. Your 7- and 28-day tests are the right instinct.

### 2. Choosing practice by knowledge type (KLI)

The Knowledge-Learning-Instruction framework (Koedinger, Corbett & Perfetti, 2012) argues that instructional principles should be matched to the learning process a knowledge component needs: memory and fluency-building, induction and refinement, or understanding and sense-making. It is a well-argued theoretical synthesis grounded in many in-vivo experiments. There are few RCTs that directly compare "type-matched" with "type-mismatched" activities. The best empirical support is indirect: interleaving helps induction-type materials but not memorization-type word lists, and elaborated feedback matters most for higher-order outcomes.\[10\]\[17\]

Implications for your six skill types:

- **Facts/terms (memory & fluency).** Production recall, FSRS spacing, immediate correct-answer feedback. Block new vocabulary initially and interleave only confusable sets (e.g., near-synonyms, minimal pairs). This is the type where spacing evidence is strongest and interleaving evidence is weakest.
- **Concepts/categories (induction).** Sorting with near-misses is exactly right. Interleave similar categories, vary examples within a category, and give explanatory feedback on *why* a near-miss falls outside. This is where interleaving's largest effects live (visual categories g = 0.67).\[8\]
- **Rules/procedures (induction + fluency).** Worked examples → adaptive fading → independent transforms, with interleaved problem types once each is learned (math g = 0.34; strong classroom evidence).\[8\] Step-level hints are appropriate. For language inflection, treat each paradigm as a procedure. I found no meta-analytic evidence on interleaving inflectional paradigms specifically; this is a gap.
- **Processes/sequences.** Step ordering is a recognition-like task and can be solved by surface cues. Add "what happens if step X is skipped" prediction items and brief self-explanation. Evidence specific to sequence-ordering activities is thin.
- **Structures/relations (diagrams).** Labelling is retrieval and fits the evidence. Connecting relations benefits from elaborated feedback. Prefer labelling from blank diagrams (production) over drag-and-drop with all labels visible once learners are past novice level.
- **Explanations/arguments (sense-making).** Self-explanation (g = 0.55) and elaborated feedback are the best-supported levers.\[14\] Claim–evidence matching is a sound scaffold. This is also where LLM grading is least reliable (see Q4), so the scored checks for this type should lean on structured formats (select the warrant, order the argument, identify the flaw), with free-text explanations graded for feedback only.

### 3. AI-generated practice from textbooks

**The largest dataset is company-run.** VitalSource has placed automatically generated (AG) questions into e-textbooks at very large scale. Its 2025 benchmark covers 16,645,791 sessions, 2,485,201 questions, 822,678 students and 14,371 textbooks (Jan 2022–Jun 2025):\[5\]

- **Difficulty (first-attempt correct):** fill-in-the-blank 61.4%, matching 80.3%, multiple choice 74.1%.\[5\]
- **Persistence after an error:** 62.1% for FITB, 72.8% for matching.\[5\]
- **Student thumbs-down:** 1.00–2.37 per 1,000 sessions. Sentence-selection changes cut thumbs-down from 1.95 to 1.39 per 1,000.\[5\]
- **Ratings are sparse.** In the 2024 EDM analysis, only 3.49% of students ever rated a question. An earlier content-improvement analysis slated roughly 0.05% of all questions for removal.\[18\]
- **Non-genuine answers:** 12.2% of incorrect FITB first attempts were non-genuine (e.g., "d", "idk") when practice was voluntary.\[19\]
- **Usage depends on incentives.** Voluntary use is low unless instructors assign or incentivise practice. When practice was assigned (19 course sections), FITB difficulty rose to 82.7% and persistence to 94.0%.\[5\]

An earlier VitalSource study found AG questions performed as well as human-authored ones on discrimination in one neuroscience courseware.\[20\]

**The learning-effect evidence is weaker than the headlines suggest.** The 2025 "Scaling the Doer Effect" replication used AI-generated questions in two semesters of one Cognitive Psychology course and reported that doing practice was related to higher exam scores.\[21\]\[22\] It is a correlational, post hoc analysis. A cross-semester comparison under different due-date policies showed about +2 exam points (≈0.23 SD).\[21\] The often-quoted "six times more effective than reading" and "causal" claims come from earlier courseware studies, not the AG data.\[23\] All of these studies are by VitalSource staff about VitalSource's product, and none is randomized.

**Independent LLM item-quality studies show substantial error rates:**

- **Item-writing flaws:** Grévisse et al. (2024) found 37% of 150 GPT-generated MCQs in computer science and medicine had at least one flaw.\[24\]
- **Overall quality:** a 2024 Learning@Scale study (Arif, Asthana & Collins-Thompson) of LLM-generated MCQs from video transcripts found that "less than 20% of questions were able to pass all quality metric tests"; good-item rates were 15–25% under automated review but 51–65% under human annotation, and 57% of items had an implausible distractor. In a controlled textbook comparison, LLM MCQs were rated lower on overall quality than textbook items (85% vs 94%), but removing items with errors largely closed the gap.\[25\]
- **Factual accuracy:** in a Hong Kong College of Emergency Medicine high-stakes exam cohort, 6% of GPT-4o-generated MCQs contained errors, and item-writing flaws were similar for AI and human items (37% vs 35%).
- **Discrimination:** in a small 2026 study, 4 of 9 LLM-authored MCQs were poor discriminators (point-biserial < 0.2).\[26\]
- **Answer keys and reviewer disagreement:** expert agreement with LLM answer keys ranged from 85% to 97.5% in a multi-agent K-12 study.\[27\] Experts disagreed sharply with each other on what needed rephrasing (7.5% vs 97.5%), so reviewer calibration matters.\[28\]

**Validation recommendations:**

1. Automated pre-checks: answer derivable from the source passage, a single correct answer, a deterministic answer checker, and a second-model adversarial solve.
2. Stratified expert review: a random sample per skill type and chapter, with an acceptance-sampling rule (e.g., reject the batch if more than 5% of sampled items have keying or factual errors), and two reviewers on a subset to measure agreement.
3. Live item analytics: first-attempt difficulty, item-rest discrimination, common wrong answers, and rating or flag rates, with automatic retirement.
4. Psychometric scaling (Rasch/IRT) for the held-out test bank, *before* it is used to judge courses.

Plan for a typical raw flaw rate of 20–40% before review. Do not plan for the less-than-1% rate implied by student flagging.

**Non-English generation.** I found no rigorous studies of LLM question generation quality in Indonesian or Arabic textbooks comparable to the English work. Expect higher error rates in morphology-heavy Arabic (vowelling, agreement) and in domain terminology. Budget proportionally more expert review there.

### 4. LLM grading of short answers and explanations

Agreement with humans is highly variable by task, subject and setup:

- **Sustainability (university, 232 answers):** four LLMs reached QWK 0.585–0.640 against a human consensus, while human inter-rater reliability was ICC 0.667–0.800.\[29\] Agreement declined at higher cognitive levels (Emirtekin, 2026).\[30\]
- **Medical short-answer questions:** GPT-4o and GPT-4.5 showed fair-to-moderate agreement (QWK < 0.55), clearly below human consistency (JMIR Medical Education, 2026).\[31\]
- **Essays:** one study found QWK of −0.04 to 0.02 for several open models on essay criteria.\[32\]
- **K-12 short answers:** GPT-4 reached κ = 0.70 against human κ = 0.75.\[33\]\[34\]
- **Heavily engineered K-12 pipeline:** a 2026 pipeline anchored with rubrics and exemplar answers reached QWK 0.834 in math and 0.951 on one task with GPT-5.\[35\]

The common acceptability threshold is QWK ≥ 0.70, plus agreement at least equal to human–human agreement.\[35\]\[36\]

**Arabic and Indonesian:**

- **Arabic:** one 2025 study on a custom environmental-science corpus reported DeepSeek-V3 at QWK 0.827, but that is a single, non-replicated dataset.\[37\]
- **Indonesian:** a BERT-based (non-LLM) Indonesian grader reached QWK around 0.5 on everything beyond easy, short, in-context answers (IAENG International Journal of Computer Science, 2025). A Universitas Indonesia study (Faza, Purnamasari & Ratna, 2025; Gemma-3-1b, 220 answers) documented both LLM variants assigning "catastrophically high" scores to a shallow, on-topic but wrong Indonesian answer.
- **Related evaluation task:** in a 2026 multilingual study of a different task (judging machine-translated conversation), human–LLM agreement was 0.885 for Arabic but only 0.696 for Indonesian, though Indonesian human–human agreement was similarly low (≈70%).\[38\]

**Verdict.** LLM rubric grading is safe for formative feedback when three conditions hold: the learner sees it as advice, a wrong judgment costs little, and the item also has a deterministic component. It is not safe for progression decisions unless calibrated locally. That means at least 200–300 human-double-scored responses per item family *and per language*, QWK ≥ 0.70 and ≥ human–human, and stability across reruns. Even then, use it only as one input to mastery, never the sole gate.

### 5. Games across subjects

**Games beat conventional instruction modestly.** Clark et al. (2016) found g = 0.33 versus non-game instruction, with augmented game designs adding g = 0.34 over base versions.\[39\]\[40\] Wouters et al. (2013) found learning d = 0.29 and retention d = 0.36. Their motivation effect (d = 0.26) was not significant. Gains depend on design and on multiple play sessions.\[40\]

**Intrinsic integration has thin evidence.** The key evidence is still Habgood & Ainsworth (2011). The intrinsically integrated version of *Zombie Division* produced greater learning than extrinsic and control versions, and children chose to play it more than seven times longer.\[41\]\[42\] That is one math game for 7–11-year-olds with small samples.\[41\] A later replication found the extrinsic version producing *more* learning, partly because the original extrinsic version removed challenge.\[43\]\[44\] There is no cross-subject meta-analysis of intrinsic integration.

**Generic quiz shells.** Kahoot-style tools show large pooled effects in meta-analyses: achievement g = 0.772, retention 1.492, motivation 0.96 (Özdemir 2025).\[45\]\[46\] These comparisons are mostly against lectures without retrieval practice, so they largely re-measure the testing effect. Wang & Tahir's 2020 review of 93 studies, and controlled comparisons with paper quizzes and clickers, found engagement gains but often no significant learning difference.\[47\]\[48\] Kahoot also reports these meta-analyses in marketing.\[46\] Conclusion: a content-agnostic shell carries the retrieval-practice benefit but adds little learning of its own. Domain-specific mechanics that *require* the target operation are better supported in principle but costly to build, and cross-subject evidence comparing the two is missing.

**Cooperative and team competition.** In Clark et al.:
- single-player non-competitive games: g = 0.45 (k = 44)
- collaborative team competition: g = 0.22 (k = 3, CI crossing zero)
- single-player competitive games: g = −0.06 (k = 4)\[39\]

Team competition significantly beat individual competition (b = 0.40), and solo non-competitive play beat both.\[49\] Sailer & Homner (2020) found combining competition with collaboration particularly effective for behavioral outcomes, with a cognitive effect of g = 0.49 overall.\[50\]\[51\] Removing 1v1 duels and individual leaderboards is well-founded. *Adding* team raids is a bet, not an evidence-backed gain. The risks are free-riding, speed pressure crowding out effortful retrieval, and anxiety. Info-gap and peer-correction tasks have support in second-language interaction research, but I did not verify effect sizes in this review.

### 6. Measuring effectiveness at scale

**Learning and performance must be separated.** Soderstrom and Bjork (2015) review "overwhelming empirical evidence" that learning can occur without performance gains and that performance gains often fail to become learning.\[52\]\[53\] In-game accuracy, streaks and mastery rates are therefore not outcome measures. Spacing and interleaving usually *lower* in-game accuracy while raising delayed retention.

**Problems with the current plan:** pretest → 7/28-day delayed test on held-out items, keeping a course live "if learners show gains".

- No counterfactual. Gains reflect re-testing effects, outside study and regression to the mean.
- Differential attrition. Learners who return at 28 days are self-selected.
- Item drift. "Held-out" items may be near-duplicates of practice items generated from the same sentence.

**Fixes:**

1. **Within-learner control:** randomly withhold a subset of skills from practice for each learner until after the 7-day test, and compare practiced vs not-yet-practiced held-out items.
2. Report intent-to-treat with attrition.
3. Calibrate held-out items with IRT.
4. Use a pretest covariate (ANCOVA), which can roughly halve the needed sample when the pre–post correlation is about 0.7.

**Sample sizes.** For individually randomized two-arm tests at 80% power and α = .05, d = 0.2 needs roughly 400 learners per arm and d = 0.1 roughly 1,600 per arm. Realistic platform effects are often 0.05–0.2 SD; the ASSISTments RCTs found 0.10–0.18 at school scale.\[54\] Classroom or team randomization inflates these numbers by the design effect.

**Tooling.** Mature tools exist:
- **E-TRIALS:** ASSISTments' RCT layer, with 84 A/B tests analysed in one methods paper, which also showed auxiliary data from non-participants can boost precision.\[55\]
- **UpGrade:** Carnegie Learning's open-source A/B framework supporting individual and group-consistent assignment.\[56\]\[57\]
- **Terracotta:** a Canvas plug-in automating consent, randomization and de-identified export.\[58\]

Copy their practices: pre-register outcomes, randomize at the right level (team-level when social features change), monitor sample-ratio mismatch, and avoid peeking.

### 7. What textbook-to-adaptive-practice systems show

- **ASSISTments:** two RCTs found g = 0.18 in Maine (43–46 schools, ~2,850–3,050 seventh graders; end of year) and 0.10 in North Carolina (63 schools, 9,073 students), measured one year after use, which is about 31% of a typical year's gain.\[54\]\[59\]\[60\]
- **Cognitive Tutor Algebra I** (mastery-based): +0.21 SD in high schools in year 2 after nothing in year 1, in a seven-state randomized study.\[61\]\[62\]
- **VitalSource:** shows that formative practice can be generated and deployed across thousands of textbooks, but learning effects rest on correlational, company-run analyses.\[5\]

I did not gather independent RCT evidence on OpenStax Tutor or ALEKS for this review, so I make no claims about them.

**Transferable lessons:**
1. Effects at scale are 0.1–0.2 SD, not the 0.5–0.7 of lab meta-analyses. Plan and power for that.
2. Implementation (assignment, incentives, teacher use) drives usage, and usage drives effects.
3. Mastery-based adaptive practice with step-level feedback is the common core of the systems with RCT support.
4. Effects can take a year to appear.

## Verdict on each part of the approach

| Component | Verdict | Reason |
|---|---|---|
| AI extracts typed skills at build time; no AI during play | **Keep** | Deterministic play allows validation and A/B testing. Add a skill-graph review step, because extraction errors propagate into every item |
| Expert reviews samples | **Change** | Use stratified acceptance sampling with explicit error thresholds plus live item analytics and auto-retirement; expect 20–40% raw flaw rates |
| Short explicit rule/explanation first | **Keep** | Supported for novices. Let pretest-proficient learners skip (expertise reversal) |
| Production-based practice (no MC) | **Change (soften)** | Keep production as the default for terms, transforms and procedures. Allow recognition and sorting for discrimination and early scaffolding; MC with good distractors is effective |
| Hint first, then explanation | **Keep, but test** | Elaborated feedback is well supported. Hint-first sequencing is untested; guard against hint-gaming and always end with the correct answer plus why |
| FSRS spacing | **Keep** | Strong evidence. Schedule at the skill level with fresh item variants for non-fact skills |
| Interleaving everywhere | **Change** | Interleave confusable categories and problem types; block initial vocabulary and expository facts (words g = −0.39) |
| Mastery gate ~85% on mixed test | **Keep, refine** | Mastery works, but 85% is arbitrary. Require multiple fresh items per skill and re-open mastery on delayed failures |
| Worked examples that fade | **Keep, make adaptive** | g = 0.48 in math. Fade by performance; avoid stacking self-explanation prompts onto every example |
| Skill-type-specific actions | **Keep** | Consistent with KLI and moderator evidence. Strengthen sequence and diagram tasks with prediction/why items |
| LLM rubric grading (feedback only) | **Keep as feedback-only** | Moderate agreement, lower on higher-order answers and in Indonesian. Never sole gate for progression |
| Team raids, info-gap, peer correction, leagues | **Change** | Team competition beats individual competition but not solo practice. Enforce individual accountability; score teams on members' delayed mastery, not speed |
| No 1v1 duels / individual leaderboards | **Keep** | Individual competition showed g ≈ −0.06 vs non-game controls\[39\] |
| Pretest + 7/28-day held-out tests | **Keep, add controls** | Right outcomes, but they need a counterfactual and IRT-calibrated items |
| Course stays live only with gains | **Change** | Uncontrolled gains are confounded. Use within-learner held-out-skill contrasts with minimum-effect thresholds and confidence intervals |
| A/B tests judged on delayed retention | **Keep** | Correct per learning-vs-performance evidence. Power for d ≈ 0.1–0.2 |

## Concrete design changes, ranked by expected impact on learning

1. **Make interleaving material-conditional** (high impact, low cost). Tag each skill as discrimination-heavy (interleave) or arbitrary-association (block, then space). This avoids an evidence-backed *negative* effect on vocabulary-type content, which matters directly for Arabic and IELTS vocabulary.
2. **Install a controlled evaluation design** (high impact on decision quality). Use within-learner randomized withholding of skills, IRT-calibrated held-out items, ANCOVA on pretest, intent-to-treat reporting, and power for d = 0.1–0.2. Use the UpGrade or E-TRIALS patterns.
3. **Strengthen feedback content** (medium-high). Every error path should end in elaborated feedback (why the answer is right *and* why the learner's answer is wrong), using the common-wrong-answer data that item analytics will reveal. Right/wrong-only feedback is near-useless (g = 0.05).\[10\]
4. **Adaptive fading and pretest skipping** (medium). Respect expertise reversal; let strong pretest performance skip examples and short-circuit to mixed practice.
5. **Harden the item pipeline** (medium; it protects everything else). Add automated solvability and keying checks, dual-review calibration, acceptance sampling, live discrimination and difficulty monitoring, and auto-retirement. Add extra review for Arabic and Indonesian.
6. **Redesign team scoring around individual accountability** (medium for motivation; uncertain for learning). Team points should come from each member's individual production on spaced, delayed items. Remove time-pressure scoring from retrieval tasks, keep a first-class solo mode, and A/B test team features against solo play.
7. **Constrain LLM grading** (risk reduction). Use it for feedback only, with per-language and per-subject calibration sets, QWK ≥ 0.70 before any use as a mastery input, and rubric-anchored exemplars. Pair free-text with structured items for scoring.
8. **Use intrinsic integration where affordable** (uncertain). Make the core mechanic *be* the cognitive operation (e.g., inflecting a word to cast a spell) rather than a quiz between levels. Test this against a plain-practice control before investing heavily.

## Notes for Tembus Tes (Indonesia; UTBK, LPDP, IELTS, CPNS; Fusha)

- **Exam prep** is where retrieval practice with feedback and spacing has its most direct payoff. Mixed practice tests also match the exam format. For UTBK quantitative sections, interleaving problem types is well supported.
- **Arabic morphology** (root-and-pattern derivation, verb conjugation) maps naturally to "transform" items and worked-example fading. I found no meta-analytic evidence specific to inflection practice or Arabic morphology, so treat this as theory-driven. Answer checkers will need normalization for hamza forms, tā' marbūṭa and optional diacritics; this is an engineering requirement, not a research finding.
- **Indonesian-language LLM grading** looks weaker than Arabic or English in the limited evidence available. Do not use it for progression without local calibration.

## Caveats and open questions

- Most effect sizes come from lab or short-term studies. At-scale effects are typically 3–5 times smaller (0.1–0.2 SD).
- Untested or thin evidence:
  - hint-first sequencing
  - the 85% mastery threshold
  - FSRS for non-fact skills
  - sequence-ordering and diagram-connection tasks
  - info-gap and peer-correction in game settings
  - intrinsic integration outside math
  - generic shells vs domain-specific games
- Production-vs-recognition evidence is contested. Adesope found strong MC effects; the case for production rests mainly on matching practice to the target skill.
- The VitalSource AQG evidence is large but company-run and correlational. Independent randomized tests of AI-generated textbook practice on delayed learning are missing.
- LLM grading results change quickly with model versions. Results from 2024–2026 papers may not hold for the models used at build time, so re-calibrate per model.
- Evidence for Indonesian and Arabic in both question generation and grading is scarce and mostly single-dataset. Evidence on L2 inflection practice was not located in this review.
- Rohrer's 61% vs 38% (d = 0.83) and Kulik's mastery effect (0.52 SD across 103 studies) have been confirmed against the original papers; Clark's session-count moderator was taken from a secondary summary and should be checked against the original before publication.
- OpenStax Tutor, ALEKS and MATHia-era independent evaluations beyond CTAI were not covered in depth here.

## Sources

1. [Active Recall Statistics: 45 Findings on the Testing Effect](https://studycardsai.com/blog/active-recall-statistics)
2. [Does research on retrieval practice translate into classroom practice?](https://my.chartered.college/impact_article/does-research-on-retrieval-practice-translate-into-classroom-practice/)
3. [(PDF) Rethinking the Use of Tests: A Meta-Analysis of Practice Testing](https://www.researchgate.net/publication/315706448_Rethinking_the_Use_of_Tests_A_Meta-Analysis_of_Practice_Testing)
4. [A Meta-Analytic Review of the Benefit of Spacing out Retrieval Practice Episodes on Retention](http://www.lscp.net/persons/ramus/docs/EPR20.pdf)
5. <https://aclanthology.org/2025.aimecon-main.36.pdf>
6. [Cepeda, Vul, Rohrer, Wixted, and Pashler, in press](https://www.yorku.ca/ncepeda/publications/CVRWP2008.html)
7. [What Is Interleaving? Definition and Study Method](https://scholarsail.com/blog/what-is-interleaving)
8. [Interleaving: when mixing topics helps you learn, and when it does not · Psychology World](https://apa.nefarius.co/blog/interleaving-study-method)
9. [Figure 1 from Similarity matters: A meta-analysis of interleaved learning and its moderators.](https://www.semanticscholar.org/paper/Similarity-matters:-A-meta-analysis-of-interleaved-Brunmair-Richter/bb5392e8eaf53a38cc0d147f301cce74cecb4436/figure/1)
10. [Google Scholar](https://scholar.google.com/scholar_lookup?title=Effects+of+feedback+in+a+computer-based+learning+environment+on+students%E2%80%99+learning+outcomes:+A+meta-analysis&amp=&author=F.+M.+Van+der+Kleij&amp=&author=R.+C.+Feskens&amp=&author=T.+J.+Eggen&amp=&publication_year=2015&amp=&journal=Review+of+Educational+Research&amp=&pages=475-511&amp=&doi=10.3102/0034654314564881)
11. [Effects of Feedback in a Computer-Based Learning Environment on Students’ Learning Outcomes](https://www.semanticscholar.org/paper/Effects-of-Feedback-in-a-Computer-Based-Learning-on-Kleij-Feskens/8bb421ee788113f3152eb5d3e442031e88fe2dad)
12. [A Meta-analysis of the Worked Examples Effect on Mathematics Performance](https://link.springer.com/article/10.1007/s10648-023-09745-1)
13. [Research Spotlight: Christina Areizaga Barbieri - College of Education & Human Development](https://www.cehd.udel.edu/research-spotlight-christina-areizaga-barbieri/)
14. [META-ANALYSIS Inducing Self-Explanation: a Meta-Analysis](https://gwern.net/doc/psychology/spaced-repetition/2018-bisra.pdf)
15. [Addendum to Effectiveness of Cognitive Tutor Algebra I at Scale](https://www.rand.org/content/dam/rand/pubs/working_papers/WR1000/WR1050/RAND_WR1050.pdf)
16. [Meta-analysis of interleaved learning 1 Running head](https://www.psychologie.uni-wuerzburg.de/fileadmin/06020400/2019/Brunmair_Richter_in_press__2019_META-ANALYSIS_OF_INTERLEAVED_LEARNING.pdf)
17. [BrunmairRichterin Press 2019 META-ANALYSISOFINTERLEAVEDLEARNING](https://www.scribd.com/document/711044262/BrunmairRichterin-press-2019-META-ANALYSISOFINTERLEAVEDLEARNING)
18. <https://educationaldatamining.org/edm2024/proceedings/2024.EDM-long-papers.16/2024.EDM-long-papers.16.pdf>
19. <https://ceur-ws.org/Vol-3444/itb23_s1p2.pdf>
20. [Discrimination of automatically generated questions used as formative practice](https://research.vitalsource.com/publications/discrimination-of-automatically-generated-questions-used-as-formative-practice)
21. [Replicating the Doer Effect with AI-Generated Questions and Why It Matters](https://get.vitalsource.com/blog/replicating-the-doer-effect-with-ai-generated-questions-and-why-it-matters)
22. [Learn by doing: An exploration of AI-generated formative practice](https://research.vitalsource.com/publications/learn-by-doing-an-exploration-of-ai-generated-formative-practice)
23. [Scaling the doer effect: A replication analysis using AI-generated questions](https://research.vitalsource.com/publications/scaling-the-doer-effect-a-replication-analysis-using-ai-generated-questions)
24. [docimological-quality-analysis-of-llm-generated-multiple- ...](https://scispace.com/pdf/docimological-quality-analysis-of-llm-generated-multiple-hhhelzpsgq.pdf)
25. [1 Generating multiple choice questions from a textbook:](https://ceur-ws.org/Vol-3487/paper7.pdf)
26. [EDITED BY Alexandra Lazareva, University of Agder, Norway REVIEWED BY](https://www.frontiersin.org/journals/education/articles/10.3389/feduc.2026.1837523/pdf)
27. [Generating AI Literacy MCQs: A Multi-Agent LLM Approach](https://arxiv.org/html/2412.00970v1)
28. [Generating AI Literacy MCQs: A Multi-Agent LLM Approach](https://arxiv.org/pdf/2412.00970)
29. [The Eras and Trends of Automatic Short Answer Grading](https://www.researchgate.net/publication/270597486_The_Eras_and_Trends_of_Automatic_Short_Answer_Grading)
30. [Automatic Short‐Answer Grading in Sustainability Education: AI–Human Agreement - Emirtekin - 2026 - Journal of Computer Assisted Learning - Wiley Online Library](https://onlinelibrary.wiley.com/doi/10.1002/jcal.70160)
31. [JMIR Medical Education - Use of Large Language Models for Automated Short-Answer Question Grading in Second-Cycle Medical Education: Performance and Consistency Evaluation Study](https://mededu.jmir.org/2026/1/e89445)
32. [Assessing the Reliability and Validity of Large Language Models for Automated](https://arxiv.org/pdf/2508.02442)
33. [Leveraging Large Language Models for Arabic Short Answer ...](https://www.ijiet.org/vol15/IJIET-V15N12-2467.pdf)
34. [Aclanthology](https://aclanthology.org/anthology-files/pdf/bea/2025.bea-1.35.pdf)
35. [Creating and Evaluating K-12 GenAI Assessment Graders Through Context Engineering](https://arxiv.org/pdf/2606.12422)
36. [Evaluating the Potential of LLMs for Better Short Answer Scoring](https://www.scitepress.org/Papers/2025/132917/132917.pdf)
37. [Leveraging Large Language Models for Arabic Short Answer Grading and Feedback Generation - Volume 15 Number 12 (2025) - International Journal of Information and Education Technology\_ijiet](https://www.ijiet.org/show-234-3131-1.html)
38. [Evaluating Communicative Success in Machine-Translated Conversation](https://arxiv.org/pdf/2609.19885)
39. [Digital Games, Design, and Learning - Douglas B. Clark, Emily E. Tanner-Smith, Stephen S. Killingsworth, 2016](https://doi.org/10.3102/0034654315582065)
40. [Do educational games work? What the meta-analyses say](https://www.peabody.kids/blog/do-educational-games-work-what-the-meta-analyses-say)
41. [Exploring the Value of Intrinsic Integration in Educational ...](https://tca2.education.illinois.edu/docs/librariesprovider23/default-document-library/j-of-the-learning-sc-2011-habgood.pdf?sfvrsn=c838d23d_2)
42. [Digital Learning Games in Artificial Intelligence in Education ...](https://www.cs.cmu.edu/~bmclaren/pubs/McLarenNguyen-LearningWithAIEDDigitalLearningGames-AIEDHandbook2022.pdf)
43. [Revisiting the Intrinsic Integration Hypothesis by Graeme Nidd](https://carleton.scholaris.ca/server/api/core/bitstreams/8f2f7c0c-85ab-4d84-8e77-be33f7498741/content)
44. [Investigating the Intrinsic Integration Hypothesis for the Design](https://escholarship.org/content/qt8453p0gf/qt8453p0gf_noSplash_cc16d5b037d4cfd009cf437abf837797.pdf?t=sgiu9f)
45. [Kahoot! Game‐based digital learning platform: A comprehensive meta‐analysis - Özdemir - 2025 - Journal of Computer Assisted Learning - Wiley Online Library](https://onlinelibrary.wiley.com/doi/10.1111/jcal.13084)
46. [Research shows Kahoot! improves student learning outcomes](https://kahoot.com/blog/2025/01/15/new-research-kahoot-improves-learning-outcomes-retention-motivation/)
47. [The effect of using Kahoot! for learning](https://www.researchgate.net/publication/338943272_The_effect_of_using_Kahoot_for_learning_-_A_literature_review)
48. [Computers & Education 149 (2020) 103818 Available online 31 January 2020](https://research.gold.ac.uk/id/eprint/39435/1/1-s2.0-S0360131520300208-main.pdf)
49. [Digital Games, Design, and Learning - Douglas B. Clark, Emily E. Tanner-Smith, Stephen S. Killingsworth, 2016](https://journals.sagepub.com/doi/10.3102/0034654315582065)
50. [A meta-analysis: Gamification in education - Scholars' Mine](https://scholarsmine.mst.edu/cgi/viewcontent.cgi?article=9073&context=masters_theses)
51. [The Gamification of Learning: a M... preview & related info](https://www.mendeley.com/catalogue/c8c24cbf-4dac-36b0-8320-e9e2ddd97f7e/)
52. [The distinction between performance and learning](https://evidencebased.education/resource/the-distinction-between-performance-and-learning/)
53. [Learning versus performance: an integrative review. - Literature - Data resources - CNGBdb](https://db.cngb.org/data_resources/literature/25910388)
54. [ASSISTments - Evidence for ESSA](https://www.evidenceforessa.org/program/assistments/)
55. [Using Auxiliary Data to Boost Precision in the Analysis of A/B Tests on an Online Educational Platform: New Data and New Results](https://arxiv.org/pdf/2306.06273)
56. [User-Centered Design to Democratize Research Experiments on](https://par.nsf.gov/servlets/purl/10528129)
57. [E-TRIALS: Empowering Data-Driven Decisions to Enhance Computer-Based Learning Platforms](https://arxiv.org/html/2502.10545)
58. [(PDF) Terracotta: A tool for conducting experimental research on student learning](https://www.researchgate.net/publication/372275332_Terracotta_A_tool_for_conducting_experimental_research_on_student_learning)
59. [July 2024 1 Arnold Ventures Social Programs That Work Review](https://evidencebasedprograms.org/uploads/assets/assistments.pdf)
60. [ASSISTments](https://evidencebasedprograms.org/programs/assistments)
61. [Addendum to Effectiveness of Cognitive Tutor Algebra I at Scale](https://www.rand.org/pubs/working_papers/WR1050.html)
62. [Effectiveness of Cognitive Tutor Algebra I at Scale](https://www.rand.org/pubs/external_publications/EP50410.html)
