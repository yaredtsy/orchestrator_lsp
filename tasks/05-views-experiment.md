# 05 An experiment: three ways to see tasks

```
views experiment
├── 1. what mockup 1 got wrong
├── 2. the fix that does not depend on the view: one click, both ways
├── 3. view A: on the code
├── 4. view B: the board
├── 5. view C: the blueprint (mockup 1's)
├── 6. what I expect, and what to watch for
└── 7. for the mockup
```

Written 2026-11-15 after you tried `mockup-1.html`. Your feedback: **it is hard to get from a task to its node**, and the way tasks are
drawn and moved through can be better: maybe a board, maybe the task shown on the node the way code is. This file does not pick one. It
puts three views behind one switch, on the same data, so you can feel the difference.

## 1. What mockup 1 got wrong

| Problem | Cause |
|---|---|
| a task and its node are two steps apart | the blueprint is a **separate place** (a context you open with a double-click). A click on a task only fills the dock |
| the blueprint is not the code you know | it draws only touched nodes, in file boxes, without the structure and calls around them. You have to map it back in your head |
| nothing answers "what is the state of the work" at a glance | a folded tree shows counts; an unfolded one is a long list |

## 2. One click, both ways

Whatever the view, these hold. They are the direct answer to "hard to go from the task to the node".

| From | Gesture | Result |
|---|---|---|
| a **leaf** anywhere (tree row, board card, dock line) | one click | the task is selected **and its node is revealed on the canvas**: brought into view, ringed. The same thing a click on a structure row does |
| a **parent** | one click | all its nodes are lit, the rest dim; the canvas fits them |
| a leaf | `↗` on hover · `Ctrl/Cmd+Enter` | the node's code |
| a **node** anywhere (card, structure row, the editor's menu) | click its task mark `✎ 2.3` | that task is selected in the tree and shown in the dock |
| a line in the dock (a touch, a need, the other side of a flag) | click | goes there |

No double-click, no separate place to enter. A task is a selection, like a node.

## 3. View A: on the code

Tasks are drawn **on the canvas you already have**. There is no task context: MAIN's structure and calls stay, and a task is a lens over them.

```
 [←] minicart › app               [ Code │ Board ]     lens: Add discount codes ▾  □ only its nodes    ⌖ ⓘ ⋯

 [ app ]─┬─[ models.py ]────┬─[ ◆ OrderRequest          ✎ 2.1 ○            ]
         │                  └─[ ƒ OrderRequest.total    ✎ 2.2 ⊘   · B.2  ! ]
         ├─[ checkout.py ]──┬─[ ƒ checkout_order        ✎ 2.3 ⊘   ✎ B.1  ! ]
         │                  └─[ ƒ cancel_checkout                          ]   dim: not in the lens
         ├┄[ discounts.py ]┄┬┄[ ◆ Discount              + 1.1 ✓            ]   a ghost, in its place
         │                  └┄[ ƒ find_discount         + 1.2 ◐            ]
         ├─[ orders.py ]────┬─[ ◆ CompletedOrder        ✎ 3.1 ○            ]
         │                  └─[ ƒ create_order          ✎ 3.2 ○            ]
         └─[ payments.py ]  …                                                  dim
```

| Thing | Rule |
|---|---|
| **the lens** | the selected task, or a root picked on the bar. Its nodes are full, everything else is dim. No lens: nothing is dim, every node with an open task shows its marks |
| a node's **task marks** | on the card, one per leaf that touches it: role, number, state. Another root's marks are grey. `!` when a flag is open on the node |
| **only its nodes** | a switch: hide what the lens does not touch. This *is* mockup 1's blueprint, now one click away and back |
| ghosts | dashed cards where they will be, as before |
| calls | still there: open a function's calls as always. A callee a task touches carries its mark, so you see the change travel along the calls |

**The task in the card**, the way `</>` shows code in the card. A `▣` button opens it:

```
┌──────────────────────────────────────────────┐
│ ▸  ƒ  checkout_order           ⌖  ↗  </>  ▣  │
│       line 11                                │
│ ──────────────────────────────────────────── │
│ ✎ 2.3 ⊘  Add discount codes      needs 1.2   │
│   Look the code up before reserving stock.   │
│   An unknown code is a ValueError, like…     │
│ ✎ B.1 ◐  Give the stock back…      agent B   │
│   Catch Exception, not only TimeoutError;    │
│   call cancel_checkout; raise again.         │
│ ! both change it                    Settle   │
│ ──────────────────────────────────────────── │
│       +5   ▣ 2   ! 1                         │
└──────────────────────────────────────────────┘
```

Each leaf's plan, three lines at most, on the node it is about. With `</>` also open, the plan sits above the code it will change.

## 4. View B: the board

The canvas's second face, one switch on the bar. Columns are states; a card is a **leaf**, named by its node; rows are the roots.

```
                      Todo             Waiting           Doing             Review     Done
 Add discount codes   ┌──────────────┐ ┌──────────────┐  ┌──────────────┐             ┌──────────────┐
 1/7 · ! 2            │✎ OrderRequest│ │✎ …total      │  │+ find_discou…│             │+ Discount    │
                      │2.1           │ │2.2 needs 1.2!│  │1.2   agent A │             │1.1           │
                      └──────────────┘ └──────────────┘  └──────────────┘             └──────────────┘
                      ┌──────────────┐ ┌──────────────┐
                      │✎ CompletedOr…│ │✎ checkout_or…│
                      │3.1           │ │2.3 needs 1.2!│
                      └──────────────┘ └──────────────┘
                      ┌──────────────┐
                      │✎ create_order│
                      │3.2           │
                      └──────────────┘
 Give the stock back  ┌──────────────┐                   ┌──────────────┐             ┌──────────────┐
 1/3 · ! 2            │+ test_cancel…│                   │✎ checkout_or…│             │✎ retry_charge│
                      │B.3           │                   │B.1 agent B  !│             │B.2          !│
                      └──────────────┘                   └──────────────┘             └──────────────┘
 Clean up logging     proposed · 4 steps · Approve…
```

| Thing | Rule |
|---|---|
| columns | Todo · Waiting · Doing · Review · Done. **Waiting is computed** (needs not done): a card moves out of it by itself |
| a card | role and node on top; number, who has it, `needs`, `!` below. Two lines, no plan text |
| rows | one per root, with its count. A root can be folded to its count |
| hover a card | cards for the **same node** in other rows light up: you see `checkout_order` twice, in two rows |
| click a card | §2: selected, the dock shows it. The board stays; **`Code`** on the bar shows its node, already revealed |
| drag a card | Todo ⇄ Doing ⇄ Review ⇄ Done, yours only. Into Waiting: no; it is not a choice |

What the board cannot show: the code. It answers "where is the work", not "what does it touch". That is why it is the second face of
the canvas and not a replacement.

## 5. View C: the blueprint

Mockup 1's, unchanged, as the third choice on the switch for comparison. If view A's **only its nodes** feels the same, C goes.

## 6. What I expect

| | A on the code | B board | C blueprint |
|---|---|---|---|
| task → node | **none: it is on the node** | one click and a switch | a double-click |
| "what does this change, and what is around it" | **best** | no | touched nodes only |
| "where is the work, who is stuck" | marks, scattered | **best** | no |
| a plan of 40 leaves across 15 files | needs the lens and *only its nodes* | fine | fine |
| new to learn | a mark on a card | nothing: everyone knows a board | a second place |

My guess: **A is the default, B is the second face, C disappears into A's switch.** The tree in the sidebar stays in all three: it is
the outline, and where you fold and zoom.

Watch for, while trying:

- Do you ever look for a task and not know which view to be in?
- In A, are the marks readable when two roots touch one node, or is it clutter?
- In B, do you miss the tree, or does the board replace it?
- Does the task in the card (`▣`) make the dock unnecessary for a leaf?

## 7. For the mockup

`tasks/mockup-2.html`, grown from `mockup-1.html`, same fixture ([04](04-mockup-1.md) §4).

| Build | Detail |
|---|---|
| the bar's switch `Code │ Board │ Blueprint` | `Blueprint` is mockup 1's context, kept as it is |
| §2's click rules, in every view | the main thing. A click on leaf `2.3` in the tree must end with `checkout_order` ringed and in view |
| view A | MAIN's canvas with `app/` and its files open, functions as cards; task marks on cards; the lens (selected task, or the bar's picker); dimming; **only its nodes**; `▣` task in the card; ghosts in place |
| view B | the board above; hover lights the same node elsewhere; drag between the four free columns; a click selects |
| the dock | unchanged, and follows the selection in all three views |
| the strip under the window | **Default view**: A · B · C, so the mockup can be opened in each |

Not to build: settling flags, agents, review (still the later mockups), calls on the canvas in view A beyond `checkout_order → check_stock,
reserve_stock, charge_payment` (enough to see a mark travel along a call).

Back: [`README.md`](README.md)
