# Tasks: a plan that knows which code it touches

Written 2026-11-15. The start of the plan: does the idea hold, what the model is, what it looks like, in what order to try it. No
implementation detail yet. As with the tours, the first thing to exist is a mockup you can click; nothing is built before you like it.

Read for it: your brainstorm, the two drafts from the web ("Phase 4: tasks", "Phase 5: handoff and the agent skill"), the web prototype's
`plan/task-management/`, and [`../ui-redesign/`](../ui-redesign/) and [`../walkthrough/`](../walkthrough/) for the surfaces this has to fit.

```
tasks
├── README (this file)   does it hold · the idea in one picture · the decisions · your open question · what to decide
├── 01-model.md          task · touch · ghost node · needs · flag · planned and as built · where it lives
├── 02-screens.md        the task tree, a task's blueprint on the canvas, ghosts, a flag and how it is settled
├── 03-phases.md         three mockups first, then the build in five steps
├── 04-mockup-1.md       the brief for the first mockup: read a plan. The fixture, with every task's plan text
└── 05-views-experiment.md  after mockup 1: three ways to see tasks behind one switch (on the code · board · blueprint), and mockup 2
```

## 1. Does it hold?

Yes. The idea that carries everything is one sentence: **a task says which nodes it will create, change and read.** Once that is written
down, the rest is not designed, it is computed:

| You want | It is |
|---|---|
| see where two agents collide before they do | two open tasks whose touches meet on one node |
| "this task must wait for that one" | a task reads or changes a node that another task creates |
| new code visible before it exists | the nodes a task creates, drawn as ghosts |
| a blueprint you can look at | a task's touches, drawn on the canvas |
| verify what an agent did | the touches it planned, beside the nodes its branch really changed |
| handoff with one id | the task: its plan, its notes, its nodes and their docs |

Four places where it can fail, and what each needs:

| Risk | Why it is real | What the design does |
|---|---|---|
| **the plan rots** | an agent finds the plan was wrong and edits other nodes; nobody updates the task | the touches are **checked against the branch** (K8): what changed without being planned shows by itself |
| **flags become noise** | "reads" is cheap to declare; ten tasks read `OrderRequest`; every change to it flags ten times | a flag is quiet (a count, never a popup), settled once and remembered (K7), and only between tasks that are open and not already ordered |
| **too many small tasks** | one node per task makes forty leaves for a feature | only root tasks are in front; a parent shows a count; you zoom in (K2, K9) |
| **the shared place** | a git ref is shared by the worktrees of one clone for free, but another machine needs a push and a fetch, and two writers need a merge | one file per task and edges written on the child make merges trivial (the old draft's point, kept); the remote comes last ([03](03-phases.md)) |

## 2. The idea in one picture

Two agents, two worktrees, one shared plan. Agent A adds discount codes; agent B fixes a stock leak.

```
  refs/vnoc/tasks  (one place, seen by every worktree)
  ┌────────────────────────────────────────────────────────────────────────────────────────────────────┐
  │ Add discount codes                agent A · worktree discount-codes                                │
  │ ├ 1 Store and look up codes                                                                        │
  │ │   ├ 1.1  + Discount            creates   app/discounts.py::Discount        ✓ done on its branch  │
  │ │   └ 1.2  + find_discount       creates   app/discounts.py::find_discount   ◐ doing               │
  │ ├ 2 Apply a discount                                                                               │
  │ │   ├ 2.1  ✎ OrderRequest        changes   · adds the code field                                   │
  │ │   ├ 2.2  ✎ OrderRequest.total  changes   · reads Discount, find_discount   ⊘ needs 1.2           │
  │ │   └ 2.3  ✎ checkout_order      changes   · reads find_discount             ⊘ needs 1.2    ! F1   │
  │ └ 3 Record it on the order       …                                                                 │
  │                                                                                                    │
  │ Give the stock back on any payment error      agent B · worktree fix-stock-leak                    │
  │ ├ B.1  ✎ checkout_order          changes                                     ◐ doing        ! F1   │
  │ ├ B.2  ✎ retry_charge            changes   · reads OrderRequest.total        ✓ done         ! F2   │
  │ └ B.3  + test_cancel_on_error    creates                                                           │
  └────────────────────────────────────────────────────────────────────────────────────────────────────┘
        │ computed, never typed in
        ▼
   ghosts    Discount (exists on A's branch only) · find_discount · test_cancel_on_error (planned)
   needs     2.2 and 2.3 wait for 1.2: they read a node that 1.2 creates
   F1        2.3 and B.1 both change checkout_order            → someone decides the order, or makes it one task
   F2        B.2 reads OrderRequest.total, 2.2 changes it      → probably no effect: dismissed once, remembered
```

## 3. The decisions

**ask** = I am choosing between two real options; say yes or no.

| # | Decision | Why |
|---|---|---|
| **K1** | **One model: a task.** A plan, a step, an epic are tasks. A task has one parent or none | your top-down way of writing: a root, its children, their children. Kept from the drafts |
| **K2** **ask** | **A leaf task writes one node** (creates it or changes it) and reads as many as it needs. A parent task touches nothing itself: what it touches is what its children touch | this is your open question; §4 |
| **K3** | **A touch has a role: creates · changes · removes · reads.** Replaces the drafts' plain "anchor" | the role is what makes ghosts, needs and flags computable |
| **K4** | **A node a task creates is a ghost** until the code exists where you are. It has an address (`app/discounts.py::find_discount`), a kind, and its task. It is drawn on the canvas and in the structure, dashed, in its future place | you can plan against code that is not there, and see it coming |
| **K5** | **"Needs" is computed where it can be.** A task that reads or changes a ghost needs the task that creates it. You can also say "needs" by hand | the blocker you described, without anyone remembering to add it |
| **K6** | **A flag is computed from two open tasks meeting on a node**: both write it · one writes what the other reads · both create the same address · one removes what the other uses | conflict caught at planning time, not at merge time |
| **K7** | **A flag is settled once, by one of five answers**, and the answer is kept: this one first · that one first · one task for both · no effect · ask the agents | "no effect" is the dismiss you asked for; "one task for both" is your merge idea; a kept answer means it does not come back |
| **K8** | **Planned and as built, side by side.** For a task with a branch, the nodes the branch really changed are read from the code and set beside the touches it planned | this is how a human verifies an agent in seconds, and how a wrong plan shows |
| **K9** | **A task is a folder.** It holds its `plan.md`, its notes, its docs. Its children are inside it in every view | "tasks hold md files", "tasks are like folders" |
| **K10** **ask** | **The plan lives in one git ref, not in the branches.** Every worktree sees every task the moment it is written. What is *done* is said per branch: "done on `discount-codes`", and it counts as landed when that branch is merged | the drafts kept tasks in each branch and could not warn across worktrees until "phase 6". Sharing is your whole point, so it is first here. The cost: the plan no longer travels inside a branch |
| **K11** | **An agent proposes, you approve.** A plan an agent wrote is *proposed* until you say yes; its ghosts and flags are already shown | you see what it would touch and collide with before it starts |
| **K12** | **A task opens as a context**, like a tour: a chip on the bar, the canvas draws its blueprint | one way of "being somewhere else", already built twice |

## 4. Your open question: one node per task?

**At the leaves, yes. Above them, no.** (K2)

| | A task may touch many nodes | A leaf writes one node |
|---|---|---|
| a flag says | "these two tasks collide somewhere" | "these two **steps** collide on `checkout_order`" |
| settling it | you reorder whole tasks | you reorder two leaves, or make them one |
| progress | a feeling | leaves done out of leaves |
| handoff | "I did part of it" | each leaf is done or not |
| the cost | none | more tasks: hidden by the tree, which shows roots first |

And your "if two tasks touch one node, make it its own task that both need" is then not a special case. It is answer three of K7:

```
   before                                   after "one task for both"
   2.3  ✎ checkout_order  (agent A)         2.3  ✎ checkout_order: the discount check and the catch-all
   B.1  ✎ checkout_order  (agent B)   →          under "Add discount codes", one owner
                                            B    needs 2.3
```

Three things keep this from being a cage:

- **Reads are free.** A leaf reads whatever it needs. Only writing is one node.
- **A node can be big.** "Change `OrderRequest`" is one leaf whether it is one field or five. A file or a folder is a node too.
- **It is a rule for plans, not a wall.** A leaf that ends up writing two nodes is shown with a mark and an offer to split. For an agent's
  plan the core insists; for yours it only says so.

## 5. What changed from the drafts

| Draft | Here |
|---|---|
| anchors: a task is "about" some nodes | **touches with a role** (K3) |
| hot node: two open tasks on a node | **flags**, of four kinds, each settled and remembered (K6, K7) |
| tasks are files in each branch; other worktrees see nothing until phase 6 | **one shared ref from the start** (K10) |
| `blocked_by`, typed in | **needs**, computed from ghosts, plus typed in (K5) |
| nothing about new code | **ghost nodes** (K4) |
| a subtask can have several parents | **one parent** (K1): a tree stays a tree; sharing is "needs" |
| `done` needs a note | kept, and **as built** is read from the branch (K8) |
| no board, a tree and a detail view | a tree, and **the blueprint on the canvas** (K12) |
| kept as they are | one model · the file per task · edges on the child · proposed until approved · the work loop of phase 5 · reveal on demand |

## 6. Decided (2026-11-15)

| # | Question | Your answer |
|---|---|---|
| **B1** | K2: a leaf writes one node? | **yes** |
| **B2** | K10: the plan in one shared ref? | **yes** |
| **B3** | Which reads are declared? | **what the step calls or needs.** When the node read does not exist yet, the read points at **the ghost node**, and the wait for the task that creates it is computed from that: you see both, the ghost among the touches and the task among the needs ([01](01-model.md) §5) |
| **B4** | Who may settle a flag? | **you, always; and the two agents, by agreeing.** One proposes an answer with a reason, the other accepts or counters. What they settle is marked *settled by the agents* and you can undo it. Joining two leaves loses nothing ([01](01-model.md) §6.1) |
| **B5** | First mockup? | **reading one plan** ([04](04-mockup-1.md)) |

Next: [`01-model.md`](01-model.md)
