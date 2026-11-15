# 03 The order of work

```
phases
├── 1. the rule: a mockup before a line of code
├── 2. three mockups
├── 3. the fixture
├── 4. then the build, in five steps
└── 5. what is left out on purpose
```

## 1. The rule

The same as for the tours. Each mockup answers one question about **use**; you go on only if the answer is yes. The architecture is
written after a mockup is liked, for what that mockup showed, not before.

## 2. Three mockups

| # | Question | You can | Faked |
|---|---|---|---|
| **M1** **Read a plan** | Is a plan easier to understand as a tree and a blueprint than as a markdown file? | unfold the tree from roots to leaves · open a root as a context · select a task and see its nodes light up · read a task's plan and touches in the dock · meet ghosts in MAIN's structure and canvas · filter *On the selected node* | everything is static: one moment in time, the README's picture |
| **M2** **Two agents** | Do I see a collision in time, and can I settle it in one click? | watch agent B's plan arrive · see `!` appear on both roots and on `checkout_order` · open the flag, read both sides, give each of the five answers and see what each does (a need appears, two leaves become one, the flag closes) · a ghost turn real when 1.2 is done and 2.2, 2.3 stop waiting | the agents are a clock, as in the tour mockup |
| **M3** **Plan, work, check** | Can I hand work to an agent and verify it without reading everything? | approve a proposed plan · hand a task to an agent (`▶`) · watch leaves go `◐` then `◎` · review one: note, planned and as built, a node that was not in the plan · send one back · stop an agent, hand the task to another, and see it continue from the notes | the clock; the diffs are two hand-written ones |

M1 first (README B5): if the plan is not pleasant to read when nothing moves, the rest does not matter.

Each mockup is one file in this folder (`mockup-1.html` …), built from `../ui-redesign/mockup.html`'s shell like the tour's. M2 and M3 grow
out of M1's file.

## 3. The fixture

Minicart, real files (`ide/v-noc/examples/minicart/app/`). Three root tasks.

**Add discount codes** · agent A · worktree `discount-codes`

| # | Role and node | Words | Reads | State |
|---|---|---|---|---|
| 1 | *Store and look up codes* | | | |
| 1.1 | `+ app/discounts.py::Discount` | a code, a percentage | | done on `discount-codes` |
| 1.2 | `+ app/discounts.py::find_discount` | by code; `None` when unknown | `Discount` | doing |
| 2 | *Apply a discount* | | | |
| 2.1 | `✎ models.py::OrderRequest` | adds `code: str \| None` | | todo |
| 2.2 | `✎ models.py::OrderRequest.total` | subtracts the discount | `Discount`, `find_discount` | waiting for 1.2 |
| 2.3 | `✎ checkout.py::checkout_order` | refuses an unknown code before reserving | `find_discount` | waiting for 1.2 |
| 3 | *Record it on the order* | | | |
| 3.1 | `✎ orders.py::CompletedOrder` | adds `discount_code` | | todo |
| 3.2 | `✎ orders.py::create_order` | copies it | `OrderRequest` | todo |

**Give the stock back on any payment error** · agent B · worktree `fix-stock-leak`

| # | Role and node | Words | Reads | State |
|---|---|---|---|---|
| B.1 | `✎ checkout.py::checkout_order` | catches every error, not only a timeout | `charge_payment` | doing |
| B.2 | `✎ payments.py::retry_charge` | waits between attempts | `OrderRequest.total` | done |
| B.3 | `+ tests/test_checkout.py::test_cancel_on_error` | | `checkout_order` | todo |

**Clean up logging** · agent C · proposed · four leaves, one of them `✎ checkout_order` (M3 only).

| Flag | Between | Kind | The answer the mockup starts without |
|---|---|---|---|
| F1 | 2.3 and B.1 on `checkout_order` | both change it | — |
| F2 | B.2 reads `OrderRequest.total`, 2.2 changes it | read while changed | "no effect": retry sends whatever the total is |

Each task needs a `plan.md` of two to six lines; the roots a little more. They are written when M1 is briefed.

## 4. Then the build

Only after M1 to M3. Each step ends in something you can use.

| # | Step | You can then | Leans on |
|---|---|---|---|
| **1** | **Tasks and touches, one checkout.** The task folder, the shared ref on one machine, the CLI to add, show, list. The tree and the dock | write a plan as tasks on nodes and read it back | M1 |
| **2** | **Ghosts and needs.** Addresses for nodes that do not exist; ghosts in the structure and on the canvas; computed needs; waiting | plan code that is not written, and see what waits for what | M1 |
| **3** | **Flags and answers, across worktrees.** The four flags, the five answers, kept | run two agents in two worktrees and be told where they meet | M2 |
| **4** | **Agents: plan and work.** `plan` (proposed), approve, `next`, `start`, `done` with a note, handoff by id; the skill | give an agent a task id and nothing else | M3, the drafts' phase 5 |
| **5** | **As built, and review.** The branch's changed nodes beside the plan; *found* touches; the review dock | verify an agent's leaf in seconds | M3 |

Later, when the above is liked in real use: other machines (pushing and fetching the ref), agents answering flags among themselves,
a tour made from a task ("walk me through what 2.3 changed").

## 5. Left out on purpose

- A board, priorities, estimates, due dates, labels. A tree, a blueprint and a dock, until one of them is missed.
- Assigning tasks to agents automatically. You hand a task over; an agent takes the next free leaf.
- Locks. A flag informs; only a need makes a task wait.
- The storage format, the merge rules of the ref, the CLI's exact commands. After the mockups.

Back: [`README.md`](README.md)
