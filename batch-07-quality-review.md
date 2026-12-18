# Batch 7 quality review

> **Status: applied.** This report reviews the pre-rewrite version (`updated_at` `2026-12-18T08:04:39Z`). Batch 7 was rewritten on 2026-12-18 at 18:36 (Asia/Shanghai). The line numbers and quotes below refer to the old version. For the current state, read Batch 7 itself.

**Rewrite result:** 9 records in 5 groups (Start here, Do now, Reference, Later, History). Every record has at most 5 steps. Record 1 is the action dashboard. Every record ends with one `Next:` line. Action steps now carry time estimates. Tables became lists because the visualizer renderer has no table support. Word count fell from 2,369 to 2,052. Mean fix length fell from 366 to 235 characters. The stale facts above are gone.

**Do this first:** open `QuestionnaireService.java` and fix its 10 compile errors with Batch 7 record 2. Budget about 30 minutes. Do not add a new service until `.\mvnw.cmd -DskipTests compile` prints `BUILD SUCCESS`.

Checked on 2026-12-18, 16:20-16:35 Asia/Shanghai. Scope: the working trees of `SpringBootIJ` and `coding-issue-visualizer`. I changed no source, batch, or tracker file. I added this report only.

## Verdict

**The diagnosis is right. The shape is not usable.**

Batch 7 answers "what is true about the code?" well. It does not answer "what do I do now?".

| Question | Answer |
| --- | --- |
| Is the technical analysis correct? | Yes for the 2026-12-17 snapshot. I re-checked 9 claims; all hold for that snapshot. |
| Is the state current? | No. You fixed two of its items before the batch's `updated_at`: the QuestionService rename and the UserService `@Service`. |
| Is it ADHD-friendly? | No. 1 of 10 i-have-adhd rules passes. 3 partly pass. 6 fail. |
| Is the direction sound? | Yes. The 11-repository / 9-service map matches the code. |

## Actual service status (2026-12-18, 16:30)

| Service | Compiles? | `@Service`? | What is left |
| --- | --- | --- | --- |
| QuestionTypeService | Yes | Yes | Nothing for the example: `getLabelByCode` uses `findByCode(...).orElseThrow(...)` correctly. |
| QuestionService | Yes | Yes | The typo is already fixed (`getQuestionByText`). Unused imports and the commented-out repository block remain. |
| UserService | Yes | Yes (new) | Six methods are still package-private. `findByRole(String)` still calls `UserRole.valueOf`. |
| QuestionnaireService | No: 10 compile errors | Yes | Record 2 and record 4 are still open. |

### Checks I ran

- `.\mvnw.cmd -B -ntp -DskipTests compile` with JDK 27 and Maven 3.10.2: `BUILD FAILURE`, `10 errors`, all in `QuestionnaireService.java`. Count by line: 35 = 2, 42 = 3, 46 = 2, 47 = 1, 58 = 2.
- Scratch copy only (`%TEMP%\sbij-probe`): I replaced `QuestionnaireService` with a minimal compiling version, then removed `.teacher(teacher)` from the two test builders.
  - `test-compile` failed with 2 errors: `cannot find symbol: method teacher(Teacher)` at `EntitySchemaAlignmentTest.java:97` and `:107`.
  - `SpringBootIjApplicationTests` failed at context start: `No property 'teacher' found for type 'Questionnaire'`, from `QuestionnaireRepository.findByTeacher_Id`.
- I did not run `.\mvnw clean verify` on your repo. It cannot pass while the main code does not compile. The last green run is the Batch 5 snapshot.
- The "missing return" in `updateQuestionnaire` is not in the 10 errors. javac skips the flow check while attribution errors exist. It will appear after you fix the reported 10. Batch 7 record 2 step 5 mentions it, so follow that step.

## Two stale facts (the newest wins are missing)

Timeline (Asia/Shanghai):

| Time | Event |
| --- | --- |
| 15:58:40 | QuestionService.java: `getQueestionByText` -> `getQuestionByText` |
| 15:59:57 | UserService.java: add `@Service` and its import |
| 16:04:39 | Batch 7 `updated_at` |
| 16:04:43 | Batch 7 file written |
| 16:23 | My compile check |

Batch 7 was written about 5 minutes after your edits. It still tells you to do work you have already done.

| Batch 7 location | It says | The code now says |
| --- | --- | --- |
| line 17, record 1 step 1 | "getQueestionByText is a spelling typo" | `getQuestionByText` at QuestionService.java:30 |
| lines 21-22, record 1 step 2 | "compiles but is not a bean"; "has no @Service annotation" | `@Service` at UserService.java:20; import at line 6 |
| lines 79-80, record 3 step 1 | "Add @Service" | done |
| line 160, record 5 map | "exists; needs @Service and public methods" | needs public methods only |
| line 199, record 6 note | "needs @Service and public methods" | needs public methods only |
| line 243, record 8 step 1 | "add @Service and public methods to UserService" | drop the "@Service" part |

The same old facts are also in Batch 6 #1 and #4 `status_note` and in `LEARNING_TRACKER.md` lines 19 and 82. Update them together if you refresh the pair.

Still true: all six UserService methods are package-private (lines 27-49). The compile error list, the `findByTeacher_Id` blocker, and the test/schema breaks have not changed.

## Accuracy audit

### Confirmed

| # | Batch 7 claim | Evidence |
| --- | --- | --- |
| 1 | QuestionService and QuestionTypeService compile. | `mvn compile` reports no error in them. |
| 2 | QuestionnaireService has 10 compile errors. | `mvn compile`: 10 errors; all listed above. |
| 3 | Questionnaire has authors and no teacher. | Questionnaire.java:25 declares `authors`; no `teacher` field exists. |
| 4 | findByTeacher_Id blocks context startup. | Scratch probe: `No property 'teacher' found for type 'Questionnaire'`. |
| 5 | Tests use `Questionnaire.builder().teacher(...)`. | EntitySchemaAlignmentTest.java:97 and :107 fail to compile. RepositoryQueriesTest.java:172 calls `findByTeacher_Id`. |
| 6 | schema.sql has `BIGINT NO NULL`, `utfmb4`, an extra `)`, and no author FK. | schema.sql:109, :115, :116; the only FK is on questionnaire_id at :113. |
| 7 | 11 repositories, 9 services: 4 existing and 5 new. Author entities have no repository. | I counted the repository and service files. QuestionAuthor and QuestionnaireAuthor are cascade children. |
| 8 | Batch 6: #2 applied; #3, #4, #5, #5_1 partly open; #1 in progress. | Matches the Batch 6 `review_status` and current code. |
| 9 | Aggregate helpers exist: OptionGroup.addOption/removeOption, Question.addAuthor, Questionnaire.AddAuthor. | All exist in the entity files. |

### Stale or imprecise

| # | Statement | Problem |
| --- | --- | --- |
| 1 | getQueestionByText is still the method name. | Stale since 15:58. |
| 2 | UserService has no @Service and is not a bean. | Stale since 15:59. |
| 3 | "A read-only teacher list can use findDistinctByTeachers_Id" (line 137). | That method returns `List<Department>` for a teacher id. It is a department list, not a teacher list. |
| 4 | "list class staff with findByGroup_IdAndRoleIn(List.of(TEACHER, TEACHING_ASSISTANT))" (line 157). | The method is on `UserGroupMembershipRepository`, not `UserGroupRepository`. The code also needs `UserGroupMembership.MembershipRole.TEACHER` and `.TEACHING_ASSISTANT` (or a static import). |

## i-have-adhd scorecard

Verdict: 1 pass, 3 partial, 6 fail.

### Rules it breaks

| Rule | Verdict | Evidence |
| --- | --- | --- |
| 1. Lead with the next action | FAIL | The first line is the quiz question "Which of the four service classes compile and which are wired?". The action order is lesson 8 of 9. |
| 3. End with one concrete next action | FAIL | The last lesson is a Batch 6 status recap. The last table has no instruction. |
| 4. Suppress tangents | FAIL | Lessons 5-7 (service map, merge advice, design rules) come before the action order. Lesson 9 is an audit of the last batch. |
| 6. Give specific time estimates | FAIL | 0 matches for minute, hour, day, or week in 2,369 words. |
| 9. Cap lists to 5 items | FAIL | 9 lessons, 43 steps, an 11-row repository table, a 6-step roadmap, and a 6-row status table. Nothing says "read this one first". |
| 10. No preamble, no recap | FAIL | Lesson 1's status repeats lesson 9's table. `@Service` appears in 8 places. The same blockers are restated in lessons 1, 2, 3, 4, and 9. |

### Rules it half-meets or meets

| Rule | Verdict | Evidence |
| --- | --- | --- |
| 2. Number multi-step tasks | PARTIAL | Steps are numbered inside each lesson. One step often holds 3-5 actions. Example: record 2 step 1 = add a field, add a constructor parameter, change the calls, remove a duplicate method. |
| 5. Restate state | PARTIAL | Lesson 1 has a "Review state". It is stale, and it has no progress count ("1 of 3 done"). |
| 7. Make wins visible | PARTIAL | It names what compiles and what is applied. It misses the two fixes you just made. |
| 8. Matter-of-fact tone for errors | PASS | It states errors directly, without drama or hedging. |

### Readability facts

- 2,369 words in 9 lessons.
- 43 `fix_aspects` paragraphs. Mean 366 characters; longest 679.
- 0 `code_snippets`. Every fix is prose inside an identifier-heavy paragraph.
- In the UI, the fix text is collapsed. The problem and markdown note are visible. The visible note on lesson 1 says "UserService ... is not a Spring bean." That is no longer true.

## The first screen, rewritten in i-have-adhd style

**Do this first: fix QuestionnaireService. It has all 10 compile errors. Follow record 2. Budget about 30 minutes.**

1. Open `QuestionnaireService.java`. Fix the 10 compile errors (record 2). About 30 min.
2. Run `.\mvnw.cmd -DskipTests compile`. It must print `BUILD SUCCESS`. About 1 min per run.
3. Pick the questionnaire owner: one teacher, or authors. Then align Questionnaire, QuestionnaireRepository, schema.sql, and the two tests (record 4). About 1 hour after you pick the model.
4. Run `.\mvnw.cmd clean verify`. The context must start and all tests must pass. About 2-3 min.
5. Make the six UserService methods `public`. `@Service` already exists. About 5 min.

**State now**

- Works: QuestionService and QuestionTypeService compile. QuestionTypeService is applied.
- Works: UserService compiles and now has `@Service`. Its six methods are still package-private.
- Broken: QuestionnaireService has 10 compile errors. The build stops there.
- Next blocker: `QuestionnaireRepository.findByTeacher_Id`. After the service compiles, Spring fails at startup with `No property 'teacher' found for type 'Questionnaire'`.
- Done by you: the QuestionService typo rename and the UserService `@Service`. Do not do them again.

**Later, in this order** (about 1-2 hours each)

1. TeacherService, with the transactional unlink exercise from Batch 5 lesson 7.
2. StudentService.
3. DepartmentService.
4. OptionGroupService.
5. UserGroupService, the largest.

**Do not show on the first screen**

- The Batch 6 audit (lesson 9). Put it in an appendix.
- The full 11-row map and merge rules (lessons 5-6). Keep them as lookup tables.
- The general design rules (lesson 7). Link them when a task needs them.

## Files and evidence

- [Batch 7](<C:/Users/ok1/Documents/GitHub/coding-issue-visualizer/batch-07-service-coverage-and-next-services.json>)
- [Batch 6](<C:/Users/ok1/Documents/GitHub/coding-issue-visualizer/batch-06-service-learning-plan.json>)
- [QuestionService.java:30](<C:/Users/ok1/Documents/GitHub/SpringBootIJ/src/main/java/com/example/springbootij/service/QuestionService.java#L30>)
- [QuestionTypeService.java](<C:/Users/ok1/Documents/GitHub/SpringBootIJ/src/main/java/com/example/springbootij/service/QuestionTypeService.java>)
- [UserService.java:20](<C:/Users/ok1/Documents/GitHub/SpringBootIJ/src/main/java/com/example/springbootij/service/UserService.java#L20>)
- [QuestionnaireService.java:35](<C:/Users/ok1/Documents/GitHub/SpringBootIJ/src/main/java/com/example/springbootij/service/QuestionnaireService.java#L35>)
- [Questionnaire.java:25](<C:/Users/ok1/Documents/GitHub/SpringBootIJ/src/main/java/com/example/springbootij/entity/Questionnaire.java#L25>)
- [QuestionnaireRepository.java:10](<C:/Users/ok1/Documents/GitHub/SpringBootIJ/src/main/java/com/example/springbootij/repository/QuestionnaireRepository.java#L10>)
- [EntitySchemaAlignmentTest.java:97](<C:/Users/ok1/Documents/GitHub/SpringBootIJ/src/test/java/com/example/springbootij/EntitySchemaAlignmentTest.java#L97>)
- [RepositoryQueriesTest.java:172](<C:/Users/ok1/Documents/GitHub/SpringBootIJ/src/test/java/com/example/springbootij/RepositoryQueriesTest.java#L172>)
- [schema.sql:109](<C:/Users/ok1/Documents/GitHub/SpringBootIJ/src/main/resources/static/schema.sql#L109>)
- [LEARNING_TRACKER.md:19](<C:/Users/ok1/Documents/GitHub/SpringBootIJ/LEARNING_TRACKER.md#L19>)

## Next

Open QuestionnaireService.java at line 35. That is the first of the 10 compile errors.
