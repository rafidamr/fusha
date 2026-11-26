# Evidence-Based Multiplayer Game Design for Haywood & Nahmad's Arabic Grammar

The best-supported design is **not a genre but a learning loop**: short explicit rule → effortful retrieval and production in which the grammar itself *is* the game move → immediate explanatory feedback → spaced, interleaved review across many sessions, played in **co-operative teams that compete against other teams** rather than in solo head-to-head duels.

## TL;DR
- No single design has been "proven best." Strong evidence does support a set of ingredients: explicit instruction, retrieval practice with feedback, spacing, interleaving, corrective feedback, mastery gating, and play spread over many sessions. Games add only a modest boost on top of this (g ≈ 0.3–0.5).
- For multiplayer, the evidence favors team-vs-team (co-op plus competition) or non-competitive play. Solo competitive play performed worst (g = −0.06 in Clark et al., 2016).
- For the book: turn each chapter into a mastery-gated "zone." Make root-and-pattern and case-ending choices the core action. Feed every learned form into a spaced, interleaved review deck that teams clear together.

## Key Findings (evidence-backed principles)

| Principle | Key evidence | Strength |
|---|---|---|
| **Explicit rule first, then practice** | Norris & Ortega (2000, *Language Learning*): explicit instruction d = 1.13 vs implicit d = 0.54. Spada & Tomita (2010): largest effect for explicit instruction on complex forms (d = 0.88).\[1\]\[2\] | Strong |
| **Retrieval practice, with feedback** | Rowland (2014, *Psych. Bulletin*): testing vs restudy g = 0.50.\[3\] With feedback g = 0.73 vs 0.39 without; recall formats beat recognition.\[4\]\[5\] | Strong (mostly lab, mostly not L2 grammar)\[5\] |
| **Spacing** | Kim & Webb (2022, *Language Learning*): 48 L2 experiments, 98 effect sizes, N = 3,411. Medium-to-large effect; longer gaps win on delayed tests; equal and expanding schedules performed equivalently.\[6\] | Strong |
| **Interleave grammar points** | Nakata & Suzuki (2019, *Modern Language Journal*): interleaved grammar practice beat blocked practice on 1-week delayed tests (d ≈ 0.64), although blocked practice *felt* better during practice.\[7\]\[8\] | Moderate (few L2 studies) |
| **Corrective feedback** | Li (2010, *Language Learning*): 33 studies, d = 0.61 (fixed) / 0.64 (random), effects maintained at delay. Lyster & Saito (2010): prompts outperform recasts in classrooms.\[9\]\[10\] | Strong |
| **Mastery gating** | Kulik, Kulik & Bangert-Drowns (1990, *Rev. Educ. Research*): 108 evaluations, mean ES 0.52.\[11\] Slavin (1990) argues the effect is smaller on standardized tests.\[12\] | Moderate |
| **Learning = the core mechanic** | Habgood & Ainsworth (2011, *J. Learning Sciences*): the intrinsically integrated version of *Zombie Division* produced more learning, and in free-choice play children spent over seven times longer on it (75.7 vs 10.28 minutes) than on the extrinsic version. | Moderate (one well-designed study) |
| **Many sessions, not one** | Clark, Tanner-Smith & Killingsworth (2016, *Rev. Educ. Research*): games vs non-game g = 0.33. Single session g = 0.08 (n.s.) vs multiple sessions g = 0.44.\[13\]\[14\] Wouters et al. (2013): serious games d = 0.29; larger effects when supplemented with instruction, played over multiple sessions, and played in groups.\[15\] | Strong |
| **Social structure** | Clark et al. (2016): single-player non-competitive g = 0.45; single-player competitive g = −0.06; collaborative team competition g = 0.22, significantly above solo-competitive (cells small, k = 3–4).\[13\]\[16\] Sailer & Homner (2020, *Educ. Psych. Review*): gamification g = .49 on cognitive outcomes; competition-plus-collaboration g = .63–.70 on motivational/behavioral outcomes, outperforming competition alone.\[17\] Chen, Shih & Law (2020, *ETR&D*): competitive DGBL overall ES = 0.386, effective for language but not for action games.\[18\] | Mixed–moderate |
| **Interaction / communicative tasks** | Mackey & Goo (2007): interaction effects on L2 grammar and lexis d = .75 immediate, 1.20 short-delayed, 0.99 long-delayed (as cited by Ziegler, 2016; figures vary across citing sources).\[19\] TBLT: Bryfonski & McKay (2019) reported d = 0.93. Xuan, Cheung & Liu (*Language Teaching Research*, 2022) re-estimated it at a more modest g = 0.61, and Boers et al. (2021, *SSLA*; Boers & Faez, 2023) argue the field is "not ripe yet" for a meaningful meta-analysis. | Moderate, contested |
| **DGBLL overall** | Dixon, Dixon & Jordan (2022, *LLT*): d = 0.50 between-groups.\[20\]\[21\] Gains concentrate on vocabulary; grammar evidence is thin.\[22\] | Moderate |

**Language apps:** In Duolingo's own study (Jiang et al., 2021, *Foreign Language Annals*; n = 225 US adults), Spanish and French learners who finished Unit 5 reached Intermediate Low in reading and Novice High in listening. That is comparable to university students at the end of their fourth semester. The study was company-run, non-randomized, and measured receptive skills, so it is weak evidence for deep grammar.

**Arabic-specific:** Indonesian and Malaysian studies on nahwu and gamification are mostly small quasi-experiments with positive but low-quality evidence. Two examples:
- Abdelhamid, Yahaya & Shaharuddin (2023, *IJARBSS*) ran an 8-week quasi-experiment with 64 students at As-Sofa International Islamic College and reported "an indirect positive effect" of gamification on Arabic grammar achievement.
- A Mastery Learning + Magic Card study with 31 eighth-graders at a West Sumatra pesantren reported t(29) = 4.509, d = 1.62.

One relevant finding: Aljasser (2026, *JLTR* 17(2)) found that 38 Indonesian learners of Arabic, like native speakers, are sensitive to roots and decompose words into root + pattern. This supports making root-and-pattern operations a central mechanic.\[23\]

## Game Design Sketch: "Fusha Guilds" (browser, team-based)

**The book:** J. A. Haywood & H. M. Nahmad, *A New Arabic Grammar of the Written Language* (London: Lund Humphries; 1st ed. 1962, published in the US by Harvard University Press; revised 2nd ed. 1965, 52 chapters; separate *Key* 1964; reprinted through 1990s, still sold by Lund Humphries).\[24\]\[25\]\[26\]\[27\]

**Core loop (5–10 min per round):**
1. **Rule card.** A 60-second explicit, original explanation of the chapter's topic (e.g., nominal sentence, sound plurals, attached pronouns, verb forms, weak verbs, i'rab).
2. **Forge/act.** The player *produces* the form to make the game move. Examples: build a word by slotting a root into a pattern to craft an item; choose the case ending to aim a spell; conjugate to open a gate. This is intrinsic integration plus recall-based retrieval.
3. **Instant elaborated feedback.** Prompt first ("check the subject's gender"), then a rule-linked explanation.
4. **Review deck.** Every form missed or learned enters a spaced, interleaved queue mixing current and earlier chapters.

**Progression:** The book's chapter order becomes the order of zones. A zone unlocks only at mastery (e.g., ≥ 80–90% on a mixed check). Bosses are interleaved reviews of the previous zones. Play is designed for short daily sessions over weeks.

**Multiplayer modes (evidence-ranked):**
- **Guild raids (co-op vs other guilds):** teammates split a sentence-building or i'rab puzzle. Leaderboards are at team level only. Supported by Clark et al. and Sailer & Homner.\[28\]\[29\]
- **Info-gap missions:** one player sees a scene and must write an MSA instruction; the partner must act on it correctly. This forces accurate production and gives built-in feedback. Supported by interaction/TBLT research.
- **Peer-correction round:** players flag and fix errors in each other's outputs. A moderate, CF-based bonus; game-key answers should verify the corrections.

**Avoid:** solo 1v1 speed duels and individual global leaderboards (g ≈ −0.06);\[30\] points and badges detached from grammar; multiple-choice-only play; blocked drill of one rule; one-off event play.

## Caveats
- Most evidence comes from labs, English L2, and vocabulary. Rigorous trials on Arabic grammar games are nearly absent, so A/B-test your own modes with delayed posttests.

## Sources

1. [Pop-up grammar, and why the two-week grammar unit lost the meta-analysis. · LanguagePlans](https://languageplans.com/pedagogy/why-pop-up-grammar-beats-grammar-units)
2. [Explicit vs. Implicit Grammar Instruction](https://www.scribd.com/doc/309585941/spada-et-al-2010-language-learning)
3. [Testing effect: Did It Replicate?](https://conyso.com/biases/bias/testing-effect/)
4. [The Testing Effect in the Psychology Classroom: A Meta-Analytic Perspective - Juliane Schwieren, Jonathan Barenberg, Stephan Dutke, 2017](https://journals.sagepub.com/doi/10.1177/1475725717695149)
5. [Testing (Quizzing) Boosts Classroom Learning: A Systematic And Meta–Analytic Review](https://gwern.net/doc/psychology/spaced-repetition/2021-yang.pdf)
6. [The Effects of Spaced Practice on Second Language Learning: A Meta‐Analysis - Kim - 2022 - Language Learning - Wiley Online Library](https://onlinelibrary.wiley.com/doi/abs/10.1111/lang.12479)
7. [The effects of interleaved and blocked corpus-based practice on L2 pragmatic development](https://www.cambridge.org/core/journals/studies-in-second-language-acquisition/article/effects-of-interleaved-and-blocked-corpusbased-practice-on-l2-pragmatic-development/5A4444ED013A13A681076AF3E6F974CB)
8. [(PDF) Nakata, T., & Suzuki, Y. (2019). Mixing grammar exercises facilitates long-term retention: Effects of blocking, interleaving, and increasing practice. Modern Language Journal, 103, 629-647.](https://www.academia.edu/40127030/Nakata_T_and_Suzuki_Y_2019_Mixing_grammar_exercises_facilitates_long_term_retention_Effects_of_blocking_interleaving_and_increasing_practice_Modern_Language_Journal_103_629_647)
9. [(PDF) Li, S. (2010). The effectiveness of corrective feedback in SLA: A meta-analysis. Language Learning, 60, 309-365.](https://www.academia.edu/2911659/Li_S_2010_The_effectiveness_of_corrective_feedback_in_SLA_A_meta_analysis_Language_Learning_60_309_365)
10. [(PDF) Oral Feedback in Classroom SLA: A Meta-Analysis](https://www.researchgate.net/publication/234580927_Oral_Feedback_in_Classroom_SLA_A_Meta-Analysis)
11. [http://rer.aera.net Research Review of Educational](https://www.uky.edu/~gmswan3/575/kulik_kulik_Bangert-Drowns_1990.pdf)
12. [DOCUMENT RESUME ED 382 567 SP 035 874 AUTHOR Anderson, Stephen A. TITLE](https://files.eric.ed.gov/fulltext/ED382567.pdf)
13. [Digital Games, Design, and Learning - Douglas B. Clark, Emily E. Tanner-Smith, Stephen S. Killingsworth, 2016](https://doi.org/10.3102/0034654315582065)
14. [\[PDF\] Digital Games, Design, and Learning](https://www.semanticscholar.org/paper/Digital-Games,-Design,-and-Learning-Clark-Tanner-Smith/acc8300902dd0a467edd2daa196b65e4e1eaaaa5)
15. [A meta-analysis of the cognitive and motivational effects of serious games.](https://docs.opendeved.net/lib/UV4GVUGT)
16. [Digital Games, Design, and Learning - Douglas B. Clark, Emily E. Tanner-Smith, Stephen S. Killingsworth, 2016](https://journals.sagepub.com/doi/10.3102/0034654315582065)
17. <https://opus.bibliothek.uni-augsburg.de/opus4/files/109056/109056.pdf>
18. [The effects of competition in digital game-based learning (DGBL): a meta-analysis](https://www.semanticscholar.org/paper/The-effects-of-competition-in-digital-game-based-a-Chen-Shih/fe04ff1fa685e84844b4db31f824ffb9f651e076)
19. [MEDIATED COMMUNICATION AND INTERACTION](https://static1.squarespace.com/static/54a3a2f9e4b010b9ae1f3631/t/594378d3bf629af2a2c68015/1497594068349/Ziegler+%282016%29+SSLA.pdf)
20. [Second language (L2) gains through digital game-based language learning (DGBLL): A meta-analysis](https://scholarspace.manoa.hawaii.edu/items/8e966948-cfc4-452c-8e5f-dd6d0ea3a6aa)
21. [(PDF) Language Learning Through Games: A Computational Linguistics Perspective](https://www.researchgate.net/publication/392636131_Language_Learning_Through_Games_A_Computational_Linguistics_Perspective)
22. [based language learning (DGBLL): A meta-analysis](https://scholarspace.manoa.hawaii.edu/server/api/core/bitstreams/df6a3c0d-9f82-40dc-8491-40c5fd2972ab/content)
23. [ABSTRACT Title of Thesis: ORTHOGRAPHIC EFFECTS IN L2 ARABIC](https://drum.lib.umd.edu/bitstreams/952baa22-c0cd-45b8-8412-537018dbc47a/download)
24. [A New Arabic Grammar of The Written Language 1965](https://www.scribd.com/doc/9701702/A-New-Arabic-Grammar-of-the-Written-Language-1965)
25. [A New Arabic Grammar of the Written Language - John A. Haywood, H. M. Nahmad - Google Books](https://books.google.co.uk/books/about/A_New_Arabic_Grammar_of_the_Written_Lang.html?id=8jtjAAAAMAAJ&redir_esc=y)
26. [A New Arabic Grammar of the Written Language - J. A. Haywood; H. M. Nahmad: 9780853315858 - AbeBooks](https://www.abebooks.com/9780853315858/New-Arabic-Grammar-Written-Language-085331585X/plp)
27. [A new Arabic grammar of the written language. By J. A. Haywood and H. M. Nahmad. Pp. ix, 637. London: Percy Lund, Humphries & Co. Ltd.; Cambridge, Mass.: Harvard University Press, 1962.](https://www.cambridge.org/core/journals/language/article/abs/new-arabic-grammar-of-the-written-language-by-j-a-haywood-and-h-m-nahmad-pp-ix-637-london-percy-lund-humphries-co-ltd-cambridge-mass-harvard-university-press-1962/FCD99EB50A6812116BE5BEF3ED16D6F8)
28. [Serious Games and Game-Based Learning](https://link.springer.com/rwe/10.1007/978-981-19-2080-6_74)
29. [Gamification of in‐class activities in flipped classroom ...](https://epub.ub.uni-muenchen.de/88556/1/Brit%20J%20Educational%20Tech%20-%202020%20-%20Sailer%20-%20Gamification%20of%20in%E2%80%90class%20activities%20in%20flipped%20classroom%20lectures.pdf)
30. [Review of Educational Research March 2016, Vol. 86, No. 1, pp. 79–122](https://journals.sagepub.com/doi/pdf/10.3102/0034654315582065)
