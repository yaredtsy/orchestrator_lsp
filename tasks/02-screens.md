# 02 The screens

```
screens
├── 1. where it lives in the window
├── 2. the task tree
├── 3. a task's blueprint on the canvas
├── 4. the dock: one task's plan and what it touches
├── 5. ghosts, outside a task
├── 6. a flag, and settling it
├── 7. review: planned and as built
└── 8. an agent's plan, before you approve it
```

First pictures, for the first mockup. The example is the README's: agent A adds discount codes, agent B fixes a stock leak, in Minicart.

## 1. Where it lives

The same three parts as a tour, with the same jobs. Nothing new to learn about the window.

| Part | Where | Shows | For a tour it was |
|---|---|---|---|
| **the tree** | a TASKS section in the sidebar, beside TOURS | the tasks, roots first; you unfold to zoom in | the route |
| **the blueprint** | the canvas, in a task's context (K12) | the nodes the task touches, each with its role, ghosts dashed, flags marked | the map |
| **the dock** | the bottom of the canvas | **one** task: its plan and its touches, or one flag, or one review | the stage |

A task opens as a context: a chip on the bar (`▣ Add discount codes ✕`), MAIN untouched behind it.

## 2. The task tree

```
┌ TASKS ─────────────────────────────── All ▾   +  ⋯ ┐
│ ▾ ◐ Add discount codes               1/7     ! 2   │   a root: leaves done · open flags
│   ▾ ◐ 1 Store and look up codes      1/2           │
│       ✓ 1.1 + Discount                             │   a leaf: its role and its node
│       ◐ 1.2 + find_discount              agent A   │
│   ▾ ○ 2 Apply a discount             0/3     ! 2   │
│       ○ 2.1 ✎ OrderRequest                         │
│       ⊘ 2.2 ✎ OrderRequest.total     needs 1.2 ! 1 │   waiting, and for what
│       ⊘ 2.3 ✎ checkout_order         needs 1.2 ! 1 │
│   ▸ ○ 3 Record it on the order       0/2           │
│ ▸ ◐ Give the stock back on any pa…   1/3     ! 2   │   agent B's, from another worktree
│ ▸ ◇ Clean up logging                 proposed      │   an agent's plan, waiting for your yes
└────────────────────────────────────────────────────┘
```

| Thing | Rule |
|---|---|
| what is in front | **root tasks only**, folded. Everything else is one click deeper, a level at a time |
| the mark | `◇` proposed · `○` todo · `◐` doing · `◎` review · `✓` done · `⊘` waiting |
| a leaf's row | its number, the role mark and **the node it writes**: the node's name is the leaf's name unless you gave it a title |
| a parent's row | its title, `done/all` leaves, and `! n` when flags are open under it |
| the right side | one thing: who has it · `needs 1.2` · `proposed` |
| the filter `All ▾` | All · Mine · On the selected node (as the tour list has) · Waiting for me (flags and reviews) |
| click | select: the dock shows it, the blueprint marks its nodes. Double-click or `Enter` on a root: open its context |
| drag | reorder among siblings; into another parent |
| a row's hover | `▶` hand to an agent (copies "work on task …") · `+` add a child |

## 3. The blueprint

A task's context on the canvas. It draws **the nodes the task touches**, in their files, and nothing else. Here: the root, with child 2 selected.

```
 [←] [Main] [▣ Add discount codes ✕] │ Add discount codes › 2 Apply a discount              ! 2   ⌖ ⓘ ⋯

   ┌ models.py ───────────────────────┐          ┌┄ discounts.py ┄┄┄ on discount-codes ┄┐
   │ ✎ ◆ OrderRequest           2.1 ○ │          ┆ + ◆ Discount              1.1 ✓      ┆
   │ ✎ ƒ OrderRequest.total     2.2 ⊘ │┄ reads ┄┄┆ + ƒ find_discount         1.2 ◐      ┆
   └──────────────────────────────────┘      ┌┄┄┄└┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┘
   ┌ checkout.py ─────────────────────┐      ┆
   │ ✎ ƒ checkout_order     2.3 ⊘ ! 1 │┄ reads
   └──────────────────────────────────┘
   ┌ orders.py ───────────────────────┐
   │ ✎ ◆ CompletedOrder         3.1 ○ │
   │ ✎ ƒ create_order           3.2 ○ │
   └──────────────────────────────────┘
```

| Thing | Rule |
|---|---|
| a card | a node the task touches: the role mark, the kind, the name, the leaf's number, the leaf's mark |
| a ghost | a dashed card, in its file; a ghost file is a dashed box, with the branch it exists on, if any |
| edges | only **reads**, from the reader to what it reads, dashed. Structure is the boxes |
| the selected task | its cards are full, the rest of the root's are dim. Selecting the root: all full |
| a flag | `! 1` on the card. A click opens it in the dock (§6) |
| a node read by the task and written by nobody in it | a small plain card at the edge, `·` |
| click a card | select its leaf: the tree and the dock follow |
| `↗` on a card | the code. A ghost has none: its `↗` is dim, tooltip *"not written yet"* |

Why a blueprint and not the call graph: the question here is "what will this change", not "what calls what". The cards are the same cards,
so `Reveal in Main` takes any of them to the structure and its calls.

## 4. The dock

One task. Left, its plan; right, what it touches and what it waits for.

```
├ 2.3  ✎ checkout_order ───────────────────────────────── ⊘ waiting · no one has it ──── ▶  ⌄ ┤
│ PLAN                                             │ TOUCHES                                   │
│ Look the code up before reserving stock.         │ ✎ checkout_order                          │
│ An unknown code is a ValueError, like "out of    │ · find_discount       ghost · from 1.2    │
│ stock": nothing is reserved, nothing is charged. │                                           │
│                                                  │ NEEDS                                     │
│ Pass the Discount on in the order; do not        │ 1.2 + find_discount   ◐ doing · agent A   │
│ compute the total here.                          │                                           │
│                                                  │ FLAGS                                     │
│                                    ✎ Edit plan   │ ! both change it · B.1, agent B   Settle  │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

| Thing | Rule |
|---|---|
| the plan | the task's `plan.md`, rendered. `✎` opens it in an editor tab. A leaf's plan is a few lines; a root's can be long, and scrolls here |
| touches | one line each: role, node, a few words. `+` adds one; a click selects the card |
| needs | what it waits for, with that task's state. Computed ones say why: *"reads a node 1.2 creates"* |
| flags | one line each, and **Settle** |
| `▶` | hand it to an agent: copies *"Work on task 2.3 of Add discount codes"* (as `+` does for tours) |
| a parent in the dock | its plan, and right: its children as rows with their marks, and the counts |
| notes | a second tab of the left side: PLAN · NOTES (3). The handoff is read here |

## 5. Ghosts, outside a task

A ghost is shown wherever its place is drawn, so you meet planned code while browsing, not only inside a task.

```
 the structure (MAIN)                                   the canvas (MAIN)
│ ▾ app                                       │          ┌┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┐
│   ▸ checkout.py                       ▣ 2  │          ┆ + ƒ find_discount                   ┆
│   ▾ discounts.py              on a branch  │          ┆     planned · 1.2 · agent A         ┆
│       ◆ Discount              on a branch  │          └┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┘
│       ƒ find_discount             planned  │
│   ▸ inventory.py                           │
```

| Thing | Rule |
|---|---|
| a ghost row | dim italic, its state at the right: `planned` · `on a branch`. Hover: the task and who has it |
| a ghost card | dashed; its meta line is its state, its task, its owner |
| a real node with open tasks | `▣ 2` on its row and its card's footer, as `▶ N` for tours: click = TASKS, *On the selected node* |
| switch | `⋯ → Show Planned Nodes`, on by default. Off: the structure is the code and nothing else |

## 6. A flag

Click `! 1` on `checkout_order`, or **Settle** in the dock. The dock shows the flag: the two leaves, side by side, and the five answers.

```
├ ! Two tasks change checkout_order ─────────────────────────────────────────────────────── ⌄ ┤
│ 2.3  Add discount codes                          │ B.1  Give the stock back on any payment…  │
│ agent A · worktree discount-codes · waiting      │ agent B · worktree fix-stock-leak · doing │
│                                                  │                                           │
│ Look the code up before reserving stock. An      │ Catch every error from charge_payment,    │
│ unknown code is a ValueError…                    │ not only TimeoutError, and release…       │
│ ──────────────────────────────────────────────────────────────────────────────────────────── │
│ [ 2.3 first ]  [ B.1 first ]  [ One task for both ]  [ No effect ]  [ Ask the agents ]       │
│ why: ______________________________________________                                          │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

| Thing | Rule |
|---|---|
| what you see | each side's own words about **this node** (its touch's words, the first lines of its plan), who has it, where, its state. Enough to decide without opening either |
| on the canvas meanwhile | the node, with **both** tasks' marks; the other task's neighbours dim around it |
| an answer | one click and an optional line of why. The dock goes back to the task. The `!` is gone from both trees |
| **Ask the agents** | the flag turns `? asked`. Each agent's next read of its task shows the question. Their talk appears here as short notes, ending in an answer one proposed and the other accepted: *settled by the agents: B.1 first · Undo* |
| **One task for both** | the dock then shows the joined leaf: both plans one under the other, each under its origin, all touches; the two old rows read `→ joined into 2.3` ([01](01-model.md) §6.1) |
| a flag you only read | stays open. Nothing nags: the count on the root is the reminder |
| where all flags are | TASKS filter *Waiting for me*: flags and reviews, newest first |

"Read while changed" looks the same, with one difference: **No effect** is the first button, because it is the usual answer.

## 7. Review

A leaf an agent finished is `◎ review`. The dock's right side becomes the table of [01](01-model.md) §7.

```
├ B.1  ✎ checkout_order ───────────────────────────── ◎ review · agent B · fix-stock-leak ── ⌄ ┤
│ NOTE FROM THE AGENT                              │ PLANNED AND AS BUILT                      │
│ Changed: the except now catches Exception and    │ ✓ ✎ checkout_order        as planned      │
│ re-raises after cancel_checkout.                 │ ! ✎ cancel_checkout       not in the plan │
│ Left out: nothing.                               │ ✓ · charge_payment        read            │
│ Unexpected: cancel_checkout raised when the      │                                           │
│ stock was never reserved; I made it safe.        │ 2 nodes changed · +9 −3 lines             │
│                                                  │                                           │
│                                                  │ [ Show the changes ]  [ Done ]  [ Back ]  │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

| Thing | Rule |
|---|---|
| the note | the agent's three parts: changed, left out, unexpected (the drafts' rule, kept) |
| the table | one row per node: `✓` as planned · `!` not in the plan · `○` planned, not touched. The blueprint shows the same marks on the cards |
| **Show the changes** | the diff of this leaf's nodes only, the surprising ones first |
| **Done** / **Back** | done, or back to *doing* with a line of why, which the agent reads |

## 8. An agent's plan

You asked an agent to plan. Its tasks arrive `◇ proposed`, already drawn: the tree, the blueprint with its ghosts, and its flags against
everyone else's open tasks. That is the review of a plan: you see what it would touch and whom it would meet.

```
├ ◇ Clean up logging ─ proposed by agent C ───────────────────────────────────────────────── ⌄ ┤
│ 4 steps · changes 6 nodes · creates 1 · reads 3                                              │
│ ! 1 flag: changes checkout_order, which 2.3 and B.1 also change                              │
│                                                                                              │
│ [ Approve ]   [ Approve without step 3 ]   [ Send back with a note ]   [ Delete ]            │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

Nothing in the code is touched and no agent starts until **Approve**.

Next: [`03-phases.md`](03-phases.md)
