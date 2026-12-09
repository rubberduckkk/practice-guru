# Practice Guru design

## Learning objective

Optimize for concepts the learner can apply unaided to an unfamiliar question about a week later, per minute spent reading, answering, and reviewing feedback. Compare formats on similar concepts at a similar delay. Track cue use separately so a correct guess or a prompted answer does not retire a concept prematurely. The continuous 30-minute session and week-long review interval are pilot defaults.

## One roadmap per prep cycle

At cycle start, take a learner-supplied roadmap by Notion title or URL. [Fast Track](https://app.notion.com/p/40b6ef14e0f0808db122d45fab27b24d) sets this cycle’s target roles, four-week schedule, priorities, and exit checklist. Follow its weekly sequence: backend foundations and workflow design, AI engineering, platform and project stories, then interview practice and applications. Run weekday practice in a single 30-minute block and reserve the roadmap’s longer blocks for sustained work.

Build a coverage list from the roadmap’s required points, including the named concepts within compound checkboxes. Link each point to its week, relevant source passages or activity, and evidence from this cycle. A3, for example, links to Database, MySQL Interview Questions, and 核心问题集. A successful index exercise advances the index objective within A3. Isolation and replica lag stay open until practiced. Where a required point lacks a passage, supply a short sourced explanation and retain the roadmap link. Keep P1 visible as optional and collect new topics in the backlog under Fast Track’s scope rule.

Plan five distinct topics per block, drawing from uncovered points in the current week and including one due review when available. Allow about five minutes per topic and five minutes for a recap. Track coverage on first practice and readiness on successful unaided application. For practical outcomes, record evidence appropriate to the task: a solved Medium problem with complexity and edge cases, a timed design walkthrough, a story rehearsal, or a learner-reported mock or application. One activity can support several points when the feedback identifies each one.

At week four, reconcile every required point and the readiness checklist. Show coverage, demonstrated outcomes, outstanding actions, and remaining weaknesses. Include both system designs and their timed runs, three project stories, two leadership examples, a mock or real interview, and applications started. Begin the real interview feedback loop on schedule, carrying gaps forward. Each subsequent cycle gets its own roadmap and progress record.

## From a Notion page to a lesson

Use [Interview Questions → Database](https://app.notion.com/p/e0a986f96b074af8930917deafa23528) as the pilot. Use its headings for navigation and choose the smallest passage that contains a coherent explanation. Keep SQL with its commentary, diagrams with their captions, and examples with the assumptions needed to solve them. Preserve the language and formatting of the notes.

For example, 索引的优缺点 can be one reading with a join example and a read/write tradeoff. Split 事务四大特性 across sessions when the discussion moves from transaction guarantees into recovery logs. For 数据库三大范式, a before-and-after table pair can support a single schema decision. Flag ambiguous or product-specific claims for verification before using them to grade an answer.

## Question selection

The default interaction is short recall or prediction. Pick another form when it tests a distinct skill more directly. Typing, selecting an option, and speaking are input methods. Choose whichever makes the answer easiest to express and evaluate.

| Form | When to use it | Database example |
| --- | --- | --- |
| Recall with optional cue | The learner needs to produce a term or fact unaided | Name the guarantee that prevents half a transfer from committing. Reveal choices on request. |
| Predict a result | A mechanism has an observable consequence | Under Read Committed, can a second transaction read a value the first transaction has written but has yet to commit? |
| Compare two cases | One changed condition alters the answer | Which of two queries can obtain date order from an index on customer and date? Only one query fixes the customer. |
| Find and fix one error | A plausible misconception has a specific correction | Correct the claim that order creation time depends on both order ID and product ID in an order-line table. |
| Complete one step | The skill is procedural | Place the order creation timestamp in the appropriate table after decomposition. |
| Explain one mechanism | A short justification reveals understanding | Explain in one sentence how linked leaves help a B+ tree scan a range. |

Store the expected answer, acceptable equivalents, a cue, a short explanation, and the supporting source blocks with each question. For speech, target about 20 seconds and allow transcript correction. For an explanation, grade one explicit criterion. End feedback after explaining the deciding detail. The [session guide](README.md#run-your-first-session) defines turn order, review, and stopping rules.

## Player and Notion integration

- **Connect once.** Authorize the standalone player for the selected Notion content, then choose the roadmap and resolve its linked source pages. Fetch paginated block children recursively. Store page and block IDs, order, and a content fingerprint for each passage. Resolve media from its source when displaying a passage. [Notion block API](https://developers.notion.com/reference/get-block-children)
- **Resume in one tap.** Store the learner’s cursor, concept history, question variants, cue use, time spent, and next review in the player. Select passages for the next block and include one due concept when available. For review, change the example and keep the underlying skill constant.
- **Refresh on open.** Compare the current source with the cached passage before using its questions. Regenerate affected items when an edit changes their basis. If a passage disappears, retire its questions and resume at the next available passage. Preserve historical attempts.
- **Capture experience in context.** From feedback, let the learner append a personal example beside the relevant passage. For corrections, show the existing and proposed wording and any supporting primary documentation. Recheck the source before writing an accepted edit, and surface intervening changes. Confirm success with a source link. [Notion connection capabilities](https://developers.notion.com/reference/capabilities)
- **Keep exploration optional.** Offer one deeper example or a related concept after completion. Identify material added from outside the notes and link its source. The learner can add it to their notes or future review.

## Pilot acceptance test

Start at Database, read a passage, answer two bounded questions, save a personal example beside the intended paragraph, and reopen the player the next day at the next passage. Edit a source block in Notion between sessions and check that its questions refresh while unrelated progress survives. About a week later, ask a fresh question on the original concept and record unaided performance and total practice time.
