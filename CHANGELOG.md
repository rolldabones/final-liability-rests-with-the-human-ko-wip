# Changelog

All notable changes to this repository are documented here. Versioning follows [Semantic Versioning](https://semver.org/). The README, CITATION.cff and this file version in lockstep; prior versions are superseded, never silently overwritten. Status until the review is complete: 검토 중인 번역본 (working translation, in review); until v0.3.10, 초벌 번역, 저자 검토 중 (machine draft under the author's review).

## v0.3.11 (2027-01-02)

Patch release: the name of the status, on Michael Paik's instruction of 2 January 2027 (KST). No translated passage changes.

- **Status:** 검토 중인 번역본 (working translation, in review), in the README, `CITATION.cff`, `LICENSE.md`, the manuscript, Appendices I and J and their reading parts. Each head note still says that the text was translated by machine, that it is not finished and that the English edition governs.
- README and `CITATION.cff` to v0.3.11.

## v0.3.10 (2026-12-28)

Patch release, after a second reading of the day's earlier release, on Michael Paik's instruction of 28 December 2026 (KST). Corrections only. A further December release, on the same instruction. Status unchanged: 초벌 번역, 저자 검토 중 (machine draft under the author's review).

- **Appendix I, question 2.14:** 영향을 받는 사람 (affected persons) in place of 이용자 (users), in the question and the check, as the English has it.
- **Chapter 3 (제3장):** the United States is identified as a plaintiff by intervention, as in English v1.14.2.
- **`CITATION.cff`:** the English source, v1.12.0, is dated 10 November 2026 again; v0.3.9 had overwritten the date.
- **README:** both statements of scope record the corrections of English v1.14.1. README and `CITATION.cff` to v0.3.10. The Korean changes have not been read by a native reviewer.

## v0.3.9 (2026-12-28)

Patch release, on Michael Paik's instruction and rulings of 28 December 2026 (KST): the corrections of the English edition v1.14.1 on statements of law, in Korean. Status unchanged: 초벌 번역, 저자 검토 중. No native reviewer has read these changes. A further December release, on his instruction of the same day.

- **Chapter 3 (제3장):** the end of *X.AI LLC v. Weiser*, and that the effect of the stay is Unknown (알 수 없음).
- **Chapters 15, 19 and 20, Appendix D (D10) and Appendix F (F6):** on whom the AI Act's obligations fall, the two-day limit for critical infrastructure and the deployer's own duty to inform (Article 26(5)).
- **Appendix J, `AI_GRC_Master_Reference_v7_14_KO.md`, and Appendix I, `AI_Audit_Due_Diligence_Checklist_v5_3_KO.md`:** statements of European Union law corrected in place, to match the English corrections of the same date. Step 1 of the role test in Part 0 read "or" where the English has "and". Versions and filenames do not move, and each carries a dated 정정 주석.
- **Checks:** files of record and reading parts changed together; `split_markdown.py --verify` confirms that the parts rebuild both byte for byte (manuscript 944,772 bytes). README and `CITATION.cff` to v0.3.9.

## v0.3.8 (2026-12-19)

Patch release, on Michael Paik's ruling of 19 December 2026 (KST): production credit lines are removed from this repository. The translation and its status are unchanged: 초벌 번역, 저자 검토 중. A further December release, as an exception to one release per repository per month.

- **README, 번역 방식 and How it was made:** still say that the text was translated by AI under the author's review, and no longer name the product.
- **`CHANGELOG.md`:** the credit is removed from earlier entries. Nothing else in them changes.
- README and `CITATION.cff` to v0.3.8.

## v0.3.7 (2026-12-15)

Patch release: the English title given in parentheses after 「인공지능 발전과 신뢰 기반 조성 등에 관한 기본법」, on Michael Paik's instruction of 15 December 2026 (KST). "...and the Establishment of a Foundation for Trust" now reads "...and the Creation of a Foundation for Trust", the translation of the Korea Legislation Research Institute (KLRI), read on 15 December 2026 (KST) at elaw.klri.re.kr, the same correction as ai-governance-for-boards v1.9.3. The Korean title, the authoritative text, is unchanged.

- **`AI_GRC_Master_Reference_v7_14_KO.md`, one line, and the `master-reference/` part that carries it:** the dated edition v7.14 does not re-version.
- README and `CITATION.cff` to v0.3.7. Status unchanged: 초벌 번역, 저자 검토 중. The English edition carries the same correction in v1.12.16.

## v0.3.6 (2026-12-13)

Patch release: the credit line in the Korean bylines, on Michael Paik's instruction of 13 December 2026 (KST) that his title at GRC Solutions Korea is Founder, not CEO.

- **Bylines.** "GRC Solutions Korea 대표이사(CEO)" now reads "GRC Solutions Korea 설립자" in the README masthead, the file of record's title page and its first part, and Appendix H's byline and signature. 설립자 is the word grcskorea.com uses for Founder.
- **`manuscript/`:** the two parts that carry those lines change exactly as the source; no size in the index changes.
- README and `CITATION.cff` to v0.3.6. Status unchanged: 초벌 번역, 저자 검토 중. The English edition carries the same correction in v1.12.15.

## v0.3.5 (2026-12-12)

Patch release: the section added to Chapter 15 in English v1.12.14, *The Organization Is the Harness* (조직이 하네스다), carried into the Korean edition the same night on Michael Paik's ruling of 12 December 2026 (KST).

- **Chapter 15, 조직이 하네스다, after 진단에서 아키텍처로,** and one sentence in 이 장에서 한 일. Translated in 한다체 under the term rulings of 10 November 2026: 본인-대리인, 배포자, 대리법 제3차 리스테이트먼트, EU 인공지능법 (제3조제1호, 제3조제4호), 거버넌스, 리스크 관리 및 컴플라이언스, 독트린, 완료의 정의, 과실에 의한 부실표시. New terms: 하네스 (harness), 신인관계 (fiduciary relationship), Lean AI(린 AI). The two quotations are given in Korean with the English in parentheses. Sources as in English v1.12.14.
- **Not touched:** the section added to Chapter 13 in English v1.12.12 is still not translated.
- **Checks:** the manuscript of record and the Chapter 15 reading part changed together; `split_markdown.py --verify` confirms that the 33 parts rebuild the manuscript byte for byte (943,647 bytes); the reading index gives the Chapter 15 part's new size (51 KB). Status unchanged: 초벌 번역, 저자 검토 중.
- README and `CITATION.cff` to v0.3.5; the citation abstract names English v1.12.14 for Chapter 15. No file is added, removed, renamed or moved.

## v0.3.4 (2026-12-08)

Patch release: a same-day correction of law, carried from English v1.12.13, on Michael Paik's ruling of 8 December 2026 (KST).

- **Chapter 3, European Union status box, and Chapter 14, the evidence pipeline paragraph.** Directive (EU) 2024/2853 applies to products placed on the market or put into service after 8 December 2026 (Article 2(1), as corrected by the corrigendum of 7 May 2026, OJ L, 2026/90364; consolidated text read on EUR-Lex on 8 December 2026). Chapter 3 read 12월 9일 후, which excluded 9 December. Chapter 14 read 12월 9일 이후, which gave the right first day. Both omitted products put into service. Both now read 2026년 12월 8일 후에, with 사용 개시, the manuscript's own term for "put into service". The Chapter 3 verification note records the re-verification of this sentence only.
- **Not touched:** the two dated editions, which state only the transposition deadline, still 9 December 2026 (Article 22(1)). The section added to Chapter 13 in English v1.12.12 is not translated here.
- **Checks:** the manuscript of record and the two reading parts changed together; `split_markdown.py --verify` confirms that the 33 parts rebuild the manuscript byte for byte. Status unchanged: 초벌 번역, 저자 검토 중.
- README and `CITATION.cff` to v0.3.4. No file is added, removed, renamed or moved.

## v0.3.3 (2026-12-01)

Patch release: the Korean house terms approved for grcskorea.com on 30 November 2026 are carried into the manuscript, on Michael Paik's instruction of that day and his rulings of 1 December 2026 (KST).

- **The three doctrine sentences** in the approved Korean form wherever the book states them: Slow AI with ~거나 (통제할 수 없거나, 설명할 수 없거나, 감사할 수 없는 AI), so that failing any one test bars deployment, and "배포의 전제 조건"; Informed Intent with 종료 조건, 가동하지 않으며 and 승인자 요건을 갖춘 사람; Final Liability with 결과의 책임 and 이름이 명시된 인간 책임자. The Conclusion's paraphrase of Informed Intent for familiars (사역마) takes 종료 조건 only.
- **"Owner" as 책임자.** 소유자 becomes 책임자 in every place (70, two of them in the Final Liability sentence), the role names included (시스템 책임자, 결정 책임자, 지정 책임자, 등록부 책임자), since 소유자 reads in Korean as an owner of property. Ownership in the accountability sense becomes 책임 소재 or 책임자 (15 places). The verb 소유하다 ("who owns the model") is not changed in this release.
- **"Named" as 이름이 명시된** in place of 이름이 특정된 (12 further places).
- **"Govern" as 통제하다, "governed" as 거버넌스가 적용된**, in place of 거버넌스하다 and 거버넌스되다 (10 places).
- **GRCnext™ Exits as 출구.** Appendix L's 이탈 becomes 출구 throughout (34 places, particles adjusted), and one 종료(Exits) in Part II becomes 출구(Exits), matching the 출구(Exits) the book already uses. 이탈 in the sense of deviation or defection, outside Appendix L, is unchanged.
- **Not touched:** the two dated editions (`AI_GRC_Master_Reference_v7_14_KO.md`, `AI_Audit_Due_Diligence_Checklist_v5_3_KO.md`). No 청렴 appears in the manuscript.
- **Checks:** every rule applied the same number of times to the manuscript of record and to the 33 parts; `split_markdown.py --verify`: 33 parts rebuild the manuscript byte for byte (936,665 bytes); no part size in the index changes. Status unchanged: 초벌 번역, 저자 검토 중.
- README and `CITATION.cff` to v0.3.3. No file is added, removed, renamed or moved.

## v0.3.2 (2026-11-26)

Patch release: the two Korean instruments stated as dated editions. On Michael Paik's rulings of 26 November 2026, recorded in DISPOSITION.md in the profile repository: thirteen repositories of the account were archived that day as dated editions.

- **`AI_GRC_Master_Reference_v7_14_KO.md` and `AI_Audit_Due_Diligence_Checklist_v5_3_KO.md`:** a note under each title, in Korean and English, says the file follows the English v7.14 or v5.3 and no later one, and is not updated. The English instruments went on to v7.16 and v5.5 and are themselves dated editions from the same day; the Korean ones will not mirror them. The same note is in the first derived part under `master-reference/`.
- **The manuscript translation is unchanged** and remains under the author's line review.
- README and `CITATION.cff` to v0.3.2. No file is added, removed, renamed or moved.

## v0.3.1 (2026-11-25)

Patch release, 25 November 2026 (KST): the author's Korean name in the edition's Korean bylines, on Michael Paik's ruling of 25 November 2026 that the Korean repositories credit him as 백선우, as the Slow AI Kitchen's Korean pages already do.

- **Bylines.** 백선우 in place of Son-U Michael Paik in the README masthead, the file of record's title page and its first part, and Appendix H's byline and signature (with the credit line as GRC Solutions Korea 대표이사(CEO), as the title page writes it). The Korean citation in the README reads 백선우(Son-U Michael Paik), so the entry still matches the English edition.
- **Kept in English.** The README's English section, LICENSE.md (the copyright line), this changelog and the commit identity keep Son-U Michael Paik. CITATION.cff keeps the family and given names and adds alias 백선우. The amendment note in Appendix I that records "Michael Paik의 명시적 결정" is a record of a ruling in the English instrument and is left as written.
- `split_markdown.py --verify`: 33 parts rebuild the manuscript byte for byte (936,660 bytes); no part size in the index changes. README and CITATION.cff to v0.3.1. Status unchanged: 초벌 번역, 저자 검토 중.

## v0.3.0 (2026-11-25)

Minor release, 25 November 2026 (KST): the Korean title, the subtitle and the register of the repository's own pages revised after feedback from a Korean reader, who proposed a more natural rendering of the README. Michael Paik ruled on 25 November 2026 to adopt the title, a subtitle faithful to the English, and the polite register for READMEs only.

- **Title.** 최종 책임은 인간에게 있다 becomes 최종 책임은 인간이 진다 ("bears", the idiomatic verb for liability), reversing the ruling of 10 November 2026. Changed everywhere outside this changelog: the README, the file of record and its 33 parts (the heading and every navigation line), the parts index, LICENSE.md and CITATION.cff. The same rendering is carried into the two body passages that translate the doctrine's name as a sentence: the Preface poem's refrain (Final Liability는 / 인간이 진다) and the short form in Chapter 1 (**Final Liability**는 인간이 진다). Appendix J's 인간에게 귀속된다 is a different rendering and is left for the line review.
- **Subtitle.** 에이전틱 시스템 시대 becomes AI 에이전트 시대, from the reader's proposal; the rest stays faithful to *A Practitioner's Guide to Governed AI in the Age of Agentic Systems*. The reader's 신뢰·거버넌스 원칙 was not taken, because it adds "trust" and drops "Practitioner's Guide", which the English text of record does not support.
- **Register.** The README and the two parts indexes move from 한다체 to 합니다체, following the reader's wording with three corrections: the register rule reads 문체(본문은 한다체), where the proposal had 문제 제기의 형식; governance, risk management and compliance stays one fixed term (거버넌스, 리스크 관리 및 컴플라이언스), not split into two; and the doctrine names are bolded one by one. The status line keeps the statement that the draft was translated with AI. The manuscript, the two instruments and their parts stay in 한다체.
- **README accuracy.** The README now states that the corrections of English v1.12.4 to v1.12.6 were also carried (v0.2.6 and v0.2.7), where it named only Chapter 15. The English section records the title change.
- `split_markdown.py --verify`: 33 parts rebuild the manuscript byte for byte (936,661 bytes) and six rebuild the Master Reference (310,107 bytes). One part size in `manuscript/README.md` updated (Appendix K, 10 to 9 KB). README and CITATION.cff to v0.3.0. Status unchanged: 초벌 번역, 저자 검토 중.

## v0.2.7 (2026-11-16)

Patch release, 16 November 2026 (KST): the mirror lines of English book v1.12.4 to v1.12.6 that correct no fact, carried in translation, with the author's line review of the same day (account-maintenance `OPEN-ITEMS.md` item 49(b)). Translated from the English text of record; laid out beside the English with the changed words, and approved by Michael Paik on 16 November 2026.

- **Chapter 3, regulatory status boxes (English v1.12.5):** the box introduction allows a later date; the United States federal box states Executive Orders 14365 and 14409 as the English does, with the date of the read; the states box re-dates Texas and New York City.
- **Chapters 7 and 16 (English v1.12.4):** who carries the obligation; the four elements no single function binds; the General Counsel's signature on the design, not on operations; the chapter summary's four components; no signature outside the risk appetite; the three attributes in the edition's list form (결정권, 감독권, 개입할 권한); the General Counsel sentence.
- **Chapters 5, 7, 9, 11, 21 and 22 and Appendix E (English v1.12.6):** Chapter 9's field list is the book's one list and the others point to it; Question 51's owner; the board approves the risk appetite and the management body owns it.
- **Terms:** pre-deployment specification is 배포 전 명세 throughout (two occurrences of 배치 전 명세 in Chapter 9 changed), following the ruled term deployer = 배포자; one particle corrected (리스크 선호도(risk appetite)를). accountable executive = 책무 임원 throughout, on the author's ruling: seven occurrences of 책임 임원 (Chapters 8, 16 and 19) changed, 책임 staying the edition's word for liability.
- The derived parts edited identically and two part sizes in `manuscript/README.md` updated; all 33 parts confirmed with `split_markdown.py --verify`, byte for byte. README and CITATION.cff to v0.2.7. Status unchanged: 초벌 번역, 저자 검토 중; the line review of the rest of the manuscript continues.

## v0.2.6 (2026-11-16)

Patch release, 16 November 2026 (KST): the three corrections of substance of English book v1.12.5, carried in translation on Michael Paik's ruling of 16 November 2026 (account-maintenance `OPEN-ITEMS.md` item 49(b)). Translated in the session of that day, from the English text of record. Status unchanged: 초벌 번역, 저자 검토 중; the three passages join the line review.

- **Appendix J, Part 1:** the December 2025 order is no longer called the most recent; Executive Orders 14365 and 14409 are named, as in English v7.15.
- **Appendix J, Part 12, Texas:** the affirmative defense for NIST AI RMF compliance, which the statute does not give, is replaced by the safe harbor of Tex. Bus. & Com. Code § 552.105(e), and the cure period applies to every noticed violation (§ 552.104). The rest of the entry, which English v7.15 also restates, is left for the line review.
- **Chapter 22, fairness note:** the Comptroller's audit as its published summary states it, with the date of the read; "currently in force" dated 16 November 2026.
- The file names and the version this edition translates (v5.3 and v7.14) are unchanged; the corrected passages say which English version they follow. The other mirror lines of English v1.12.4 to v1.12.6, which correct no fact, are listed in item 49(b) for the line review.
- The derived parts edited identically, Korean navigation lines unchanged, and the size of the fourth `master-reference/` part in its index updated (62 to 63 KB); `manuscript/` (33 parts) and `master-reference/` (6 parts) confirmed with `split_markdown.py --verify`, byte for byte. README and CITATION.cff to v0.2.6.

## v0.2.5 (2026-11-16)

Patch release, 16 November 2026 (KST): the author's line review of the Chapter 15 text added in v0.2.3 (account-maintenance `OPEN-ITEMS.md` item 48(b)). The two new paragraphs and the eight changed passages were laid out beside English v1.12.3 with a literal back-translation; Michael Paik approved the review's recommendations on 16 November 2026.

- **Terms.** particularized facts = 구체적이고 특정된 사실(particularized facts), where v0.2.3 dropped "particularized"; yellow flag = 주의 신호(yellow flag), so that it pairs with 경고 신호 for red flag; red-flag liability 귀속된다, the edition's word for "attaches", replacing 붙는다. Accepted as rendered in v0.2.3: 제소 청구(demand), 기업적 타격(corporate trauma), 형평법원 규칙(Court of Chancery Rule) 23.1.
- **Wording.** The Arize passage attaches "as the 2021 complaint described it" to Boeing's board, as the English does, not to the crash; the *Caremark* defense passage reads 경영진의 문서화된 대응 (management's documented responses).
- No other passage of Chapter 15 changes; the review read only the text added in v0.2.3. The edition's status stays 초벌 번역, 저자 검토 중 until the line review of the whole manuscript is complete.
- `manuscript/16-chapter-15-principal-agent-risk-at-machine-speed.md` edited identically, its Korean navigation lines unchanged; all 33 parts confirmed with `split_markdown.py --verify`, byte for byte. README and CITATION.cff to v0.2.5.

## v0.2.4 (2026-11-16)

Patch release, 16 November 2026 (KST): three links to the English instruments pinned to the version this edition translates. English book v1.12.5 reissued Appendices I and J as v5.4 and v7.15 and removed v5.3 and v7.14 from its main branch, so the status lines of `AI_Audit_Due_Diligence_Checklist_v5_3_KO.md` and `AI_GRC_Master_Reference_v7_14_KO.md`, and the same line in the first `master-reference/` part, pointed at files that no longer exist there (account-maintenance class F2). Each now points to the file at the English tag v1.12.0. The `master-reference/` index's sentence that each part corresponds to the English part of the same name now names English v1.12.0, because v1.12.5 renamed two English parts. No translated text changes; the corrections of English v1.12.5 are not carried here and are reported for the line review. README and CITATION.cff to v0.2.4. Status unchanged: 초벌 번역, 저자 검토 중.

- `master-reference/` confirmed with `split_markdown.py --verify`, byte for byte.

## v0.2.3 (2026-11-16)

Patch release, 16 November 2026 (KST): Chapter 15 carries, in translation, the correction of English v1.12.3 for *In re The Boeing Co. Derivative Litigation*, Consol. C.A. No. 2024-1210-MTZ (Del. Ch. Aug. 13, 2026), on Michael Paik's instruction of that day that the Korean edition take the corresponding changes now. Translated in the remediation session, in the terms the chapter already uses; case names, citations and pinpoints in English, as the edition writes them. README and CITATION.cff to v0.2.3, in lockstep. Status unchanged: 초벌 번역, 저자 검토 중 (machine draft under the author's review); the two new paragraphs and the eight changed sentences join the line review (`account-maintenance` `OPEN-ITEMS.md` item 48(b)).

- **Chapter 15, mirroring the English:** the count of decisions in the trajectory; the opening of the *Sanford* paragraph; two new paragraphs on the 2026 decision after the *Sanford* commentary; the trajectory paragraph; the Arize paragraph; the *Caremark* defense paragraph; the disclosure-reality paragraph, with the scienter standard restated; the pleading-stage paragraph; the chapter summary. The English glossary sub-entry has no counterpart here, because this edition translates v1.12.0, which has no glossary.
- `manuscript/16-chapter-15-principal-agent-risk-at-machine-speed.md` re-derived from the corrected file of record, its Korean navigation lines unchanged (the account's `split_markdown.py` writes English navigation), and its size in `manuscript/README.md` updated; all 33 parts confirmed with `split_markdown.py --verify`, byte for byte (934,652 bytes).

## v0.2.2 (2026-11-10)

Patch release, 10 November 2026 (KST): the three HIGH rows the account sweep reported at this repository's clone. No translated text changed and the parts are not regenerated. README and CITATION.cff to v0.2.2, in lockstep. Status unchanged: 초벌 번역, 저자 검토 중 (machine draft under the author's review).

- **Broken internal link (sweep B2).** `AI_Audit_Due_Diligence_Checklist_v5_3_KO.md`, the paragraph on IDs and Master Reference parts (line 21), linked the Master Reference by its English file name, `AI_GRC_Master_Reference_v7_14.md`, which is not in this repository; it now links `AI_GRC_Master_Reference_v7_14_KO.md`. A search of every file for the three English file names that have a `_KO` counterpart found no other relative link: the remaining mentions are the status-line links to the English edition, the text of record, on GitHub, and the source list of the v0.1.0 entry below.
- **README version strings (sweep C1).** The check reads the first version on README lines 1 to 25, and line 20 named the English edition's v1.12.0 there, so the README read as both 0.2.1 and 1.12.0. The sentence now ends 그 2026년 11월 10일 판인 v1.12.0을 번역한 것이다 in place of 그 v1.12.0(2026년 11월 10일)을 번역한 것이다: the same meaning and provenance, with the version written as line 12 already writes it, followed directly by its particle, a form the check does not read. E4 still lists lines 12 and 20 as inventory, as it lists every other version a README names.
- **Derived-parts index (sweep E1).** The guard finds a parts index by the source sentence `split_markdown.py` writes at its head, in English, and both indexes carried that sentence only in Korean, so the sweep reported the two files of record (930,473 and 309,270 bytes) as oversize with no derived-parts index and never ran the rebuild check on them. `manuscript/README.md` and `master-reference/README.md` now carry the English sentence after the Korean one; their tables and the parts are unchanged. `split_markdown.py --verify` passes before and after: 33 parts rebuild the manuscript byte for byte (930,473 bytes) and six rebuild the Master Reference (309,270 bytes), so nothing was regenerated. The v0.1.0 entry's statement that the parts follow the account's index format held for the parts table and not for this sentence. The indexes were made by `assemble_ko.py`, which is not in this repository; a regeneration keeps the sentence, and `split_markdown.py` writes it.

## v0.2.1 (2026-11-10)

Patch release, 10 November 2026 (KST): the citations approved. Michael Paik approved the 422 citation-bearing blocks of the Korean text (Legal Terms and Citations v0.1, Part C) on 10 November 2026, with no correction. No change to the text. README (what remains: the line review of the rest of the text) and CITATION.cff to v0.2.1, in lockstep. Status unchanged: 초벌 번역, 저자 검토 중 (machine draft under the author's review).

## v0.2.0 (2026-11-10)

Minor release, 10 November 2026 (KST): the term rulings. Michael Paik approved every recommendation in Part A of Legal Terms and Citations v0.1 on 10 November 2026, the six consistency terms of v0.1.0 included. Applied by script (`apply_rulings.py`) to the batch output and the edition re-assembled, so v0.1.0's hand edits carry over; 183 changes, each checked against its English context. Status unchanged: 초벌 번역, 저자 검토 중 (machine draft under the author's review).

- **deployer** = 배포자: 11 occurrences of 배치자 (Chapters 13 and 19, Appendix H).
- **General Counsel** = 법무총괄: 22 occurrences of 최고법무책임자 (Chapter 12) and 법무총괄책임자 (Appendix J, Parts 1 to 3), with the following particle adjusted; every one renders "General Counsel" in the English, none "Chief Legal Officer".
- **risk appetite** = 리스크 선호도: 26 occurrences of 리스크 성향, particles adjusted; the Conclusion's heading now reads 어떤 리스크 선호도도 정당화할 수 없는 것, and the table of contents with it.
- **trustworthiness** = 신뢰가능성: 13 changes, only in blocks where the English says trustworthiness and not reliability; the adjective "trustworthy" keeps 신뢰할 수 있는.
- **operational catechism** = 운영 교리문답: 28 changes, including Chapter 5's 운영 문답서 and the bare 문답 where the English says catechism (the Conclusion, Appendix N, Appendices I and J).
- **assumption register** = 가정 등록부 (2) and **agent registry** = 에이전트 레지스트리 (8), following the appendix titles.
- **validation** = 확인: 65 changes, only in blocks where the English says validation and not verification, so the TEVV pair 검증·확인 is untouched. Exception: training, validation and test data sets keep 학습, 검증, 테스트 데이터셋, the standard rendering of that phrase. Flagged for the line review: a block that also uses 검증 for another English word (check, test) would have changed with it.
- **QMS** = 품질경영시스템: 5 occurrences of 품질관리시스템, including the US FDA Quality Management System Regulation in Chapter 20.
- **Soetsu Yanagi** = 야나기 무네요시 (2); **KRW 30 million** = 3,000만 원 (1).
- Parts regenerated; `manuscript/` and `master-reference/` confirmed with the account's `split_markdown.py --verify`, byte for byte. README (term rulings done; what remains is the line review, citations first) and CITATION.cff to v0.2.0, in lockstep.

## v0.1.0 (2026-11-10)

First release, 10 November 2026 (KST): the Korean machine draft of English v1.12.0, published for the author's line review. Decided by Michael Paik on 10 November 2026: this repository, the Informed Intent gloss 정보에 기반한 의도, a fresh translation from v1.12.0 with the approved v0.2 title page carried over, and Appendices I and J translated and shipped here.

### Source and run
- **Source.** English v1.12.0, tag `v1.12.0` at commit 0e94a8d of [final-liability-rests-with-the-human-book-wip](https://github.com/rolldabones/final-liability-rests-with-the-human-book-wip): the 32 manuscript parts after the table of contents, the six parts of `master-reference/` (Appendix J, v7.14) and `AI_Audit_Due_Diligence_Checklist_v5_3.md` (Appendix I, v5.3) split in two at its section 5. A SHA-256 of each source text is kept with the batch file.
- **Run.** 40 translation requests with `max_tokens` 128,000 (the model's maximum output), submitted 10 November 2026 at 14:47:57 KST and reported ended at the 14:53 poll. 40 succeeded; every request stopped on `end_turn`, none on `max_tokens`; 399,585 input and 663,230 output tokens; USD 7.43, the fall in the Console credit balance across the run.
- **Instructions.** Job E of the 10 November 2026 review build (register 한다체; doctrine names in English with the Korean gloss at first use in each file; the closing line in English; fixed terms), updated to v1.12.0. Added for this run, as assumptions awaiting the author's ruling: principal-agent = 본인-대리인 (an AI agent is always 에이전트); compliance theater = 보여주기식 컴플라이언스; Fast AI = 빠른 AI; Three Lines Model = 3선 모델; Punchlist = 펀치리스트; Unknown = 알 수 없음(Unknown).
- **Recorded error, no effect found.** The instructions for the two instruments, as submitted, named Appendix I as the Master Reference and Appendix J as the Checklist, the reverse of the English README; the correction was made three minutes after submission. The instruments' source texts carry no Appendix I or J label and neither do their translations, and every 부록 I and 부록 J in the manuscript was checked in context and refers to the right instrument. The batch's request IDs carry the swap (I- holds the Master Reference, J- the Checklist); assembly maps them to the right files, and the as-submitted request file is kept.

### Checks
- Every file against its English source by script: heading levels in order, table rows, link targets, GRCnext™ marks and the closing line all match; the Korean-to-English ratio of non-space characters lies between 0.43 and 0.59 across the 40 files, so no file is abridged (Appendix F's apparent shortfall is whitespace padding in the English tables).
- Client = 고객사 wherever the English capitalizes Client; 고객 elsewhere renders "customer".
- 422 blocks carrying a legal citation: every number in the English block checked against the Korean block. Eight flags, each read by hand and each a rendering (ranges as 제24조~제26조, KRW 30 million as 3,000만 원, EUR 15M as 1,500만 유로), not an error.
- `manuscript/` (33 parts) and `master-reference/` (six parts) confirmed with the account's `split_markdown.py --verify`: each set rebuilds its file of record byte for byte.

### Assembled, not translated
- Title page: the approved v0.2 title page (title, the English title as second line, subtitle, author and position), with the status label added.
- Table of contents: generated from the translated part and chapter headings, so it cannot disagree with them; Informed Intent glossed at its first appearance there.
- Parts named after their English counterparts, with the account's navigation sentinels and index format, so the account's verifier applies unchanged.

### Hand edits to the model output
- Chapter 4: two em dashes the model introduced (the English has none) replaced by a parenthesis and by commas.
- Appendix J: its title rendered 마스터 참조 파일 changed to 마스터 레퍼런스 파일, the form the manuscript uses.

### Open for the author's review
- Terms needing a ruling, with recommendations: deployer, General Counsel, risk appetite, trustworthiness, operational catechism, the register and registry names, verification and validation, QMS, Soetsu Yanagi, money style, and the consistency terms above. Every ruling is applied across all files in one pass and logged here.
- The line review itself, legal terms and citations first. On completion the status label changes and the edition is released as v1.0.0.

**Final Liability rests with the Human.**
