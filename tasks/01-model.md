# 01 The model: task, touch, ghost, needs, flag

```
model
├── 1. the words
├── 2. a task
├── 3. a touch
├── 4. a ghost node
├── 5. needs
├── 6. a flag, and its five answers
├── 7. planned and as built
├── 8. what is stored, what is computed
└── 9. where it lives
```

Small on purpose. Seven words, and most of what you see is computed from two of them.

## 1. The words

| Word | Meaning |
|---|---|
| **task** | a piece of work with a title and a plan. Has one parent or none. A task with no children is a **leaf** |
| **touch** | a line in a task: *this task creates / changes / removes / reads this node* |
| **ghost** | a node some task creates, that is not in the code where you are |
| **needs** | task X cannot start before task Y is done |
| **flag** | two open tasks meet on a node in a way that may matter |
| **answer** | how a flag was settled, kept so it does not come back |
| **as built** | the nodes a task's branch really changed, read from the code |

## 2. A task

| Has | Notes |
|---|---|
| a title, a `plan.md` | the plan is yours or the agent's words: what, why, how. A leaf's plan can be two lines |
| a parent, a place among its siblings | one parent (K1). The number you see (`2.3`) is its place, not its name |
| a status | *proposed* · *todo* · *doing* · *review* · *done* |
| who has it, and where | `agent A · worktree discount-codes`. Empty when free |
| its touches | §3. Only a leaf has its own |
| notes | what happened, by whom: the handoff |
| docs | requirement, note, warning: the drafts' three kinds, kept |

| Rule | Why |
|---|---|
| a parent's touches, progress, flags and needs are **its children's, added up** | you read a root and see the whole; you never fill a parent in |
| a parent is done when its children are | no parent is ticked by hand |
| *proposed* is an agent's plan before you approve it (K11) | |
| an agent's *done* is *review* until you look (the drafts' rule, kept) | |

## 3. A touch

| Role | Mark | The node | Example |
|---|---|---|---|
| **creates** | `+` | does not exist yet: an address, a kind | `+ app/discounts.py::find_discount` |
| **changes** | `✎` | exists | `✎ checkout_order` |
| **removes** | `−` | exists | `− orders.py::hello` |
| **reads** | `·` | exists, or is a ghost | `· OrderRequest.total` |

| Rule | Why |
|---|---|
| a leaf has **one** writing touch (`+` `✎` `−`) and any number of reads (K2) | |
| a touch can carry a few words: `✎ OrderRequest · adds the code field` | the difference between "they collide" and "they collide on what" |
| moving or renaming is a `✎` whose words say so, with the new address | one role less to learn; the ghost rule covers the new address |
| a touch on a node that is gone keeps its name and says *gone* | the drafts' soft link, kept |
| touching a folder or a file means all of it | "restructure `app/`" is honest about its size, and flags against everything inside |

## 4. A ghost node

A node that a `+` touch names, seen from where it does not exist.

| State | Means | Looks |
|---|---|---|
| **planned** | no code anywhere | dashed outline, `+`, the task's number |
| **on a branch** | the code exists in another worktree or branch, not in yours | dashed outline, the branch's name |
| **here** | the code is in your checkout | a normal node. The touch stays: "created by 1.1" |

| Rule | Why |
|---|---|
| a ghost has an address and a kind, so it has a **place**: under its file, which may be a ghost too | it can be drawn in the structure and on the canvas where it will be |
| a ghost becomes real by its address: when code appears there, they are the same node | no step for anyone |
| a ghost can be read, changed and documented like a node | you plan the second step before the first is built; its doc is its spec |
| a ghost has no code to show: its card shows its task and its plan | |

## 5. Needs

| Comes from | Example |
|---|---|
| **a ghost** (computed, K5): a task reads or changes a node that another task creates | 2.3 reads `find_discount`; 1.2 creates it; so 2.3 needs 1.2 |
| **an answer** to a flag: "this one first" | B.1 needs 2.3 |
| **you**, by hand | "do not start 3 before legal says yes" |

**A read of a node that does not exist yet** is a read of the ghost. The touch names the node (`· find_discount`, a ghost); the need names the
task (1.2). Both are shown, each in its place: the ghost answers "what will I use", the task answers "what am I waiting for, and who has
it". Nobody types the need; when the ghost becomes real, the need is gone by itself.

A task whose needs are not done is **waiting** (`⊘`), and says for what. A loop is refused when it is made, with the loop named.

A need can cross parents: 2.3 sits under "Apply a discount" and waits for 1.2 under "Store and look up codes". In the tree a waiting
task shows what it waits for; the parent of the thing it waits for shows that something waits on it.

## 6. A flag

Computed from every pair of **open** tasks that are not parent and child, and not already in order by a need.

| Flag | When | Usually means |
|---|---|---|
| **both change it** | two writing touches on one node (or one inside the other: a function and its file) | pick an order, or make it one task |
| **read while changed** | one reads what the other writes | often nothing; sometimes the reader's plan is now wrong |
| **both create it** | two `+` on one address | one of them is redundant |
| **used while removed** | one removes what the other reads or changes | stop and talk |

**Five answers** (K7). An answer is kept with who gave it and a line of why.

| Answer | Effect |
|---|---|
| **this one first** / **that one first** | a need between the two leaves. The flag is closed |
| **one task for both** | the two leaves become one, under one of the parents; the other parent needs it |
| **no effect** | closed. Nothing changes. For a read that does not care |
| **ask the agents** | stays open, marked *asked*; the question goes to both tasks as a note. Their replies are notes on the flag. Anyone can then give one of the other four answers |

### 6.1 Who answers, and what joining keeps

| Who | How |
|---|---|
| **you** | one click, any answer, any time. You can undo an answer the agents gave |
| **the two agents** | they talk on the flag: one proposes an answer with a reason, the other accepts or proposes another. An accepted answer is kept, marked *settled by the agents*, and is listed for you under *Waiting for me* until you have seen it. No reply from one side: the flag stays *asked* |

**One task for both** makes a new leaf out of two. Nothing is thrown away:

| Of the two leaves | In the joined leaf |
|---|---|
| the plans | both, whole, one under the other, each under its origin: *"From 2.3 · Add discount codes"*, *"From B.1 · Give the stock back…"*. Whoever takes the leaf reads both and may then write one plan over them; the two originals stay in its history |
| the touches | all of them. The one node both wrote is written once; the reads are added up |
| the notes, the docs | all, in order of time, each with where it came from |
| the needs, and what waits for them | carried over: what needed either leaf now needs the joined one |
| the two leaves themselves | stay in their trees as one closed row each: `→ joined into 2.3`. The count of each parent is right, and **Split Again** on the joined leaf puts both back |
| who has it | one of the two, agreed between the agents or picked by you. The other root gets a need on the joined leaf |

| Rule | Why |
|---|---|
| a flag **comes back** only if one of the two touches changes (new words, a new role) | a settled thing stays settled; a changed plan is a new question |
| a flag is on the **node**, between two **leaves**; parents show a count | you settle it where it is |
| a flag never stops anyone by itself | it is information. Only a need makes a task wait |
| a flag between *proposed* tasks is shown before approval | it is one of the reasons to say no |

## 7. Planned and as built

A task that is *doing*, *review* or *done* has a branch. The core already knows which nodes differ between that branch and where it started.

| Planned | As built | Shown as |
|---|---|---|
| `✎ checkout_order` | changed | `✓` as planned |
| `✎ OrderRequest` | not changed | *planned, not touched* |
| — | `gateway.py::send_charge` changed | **not in the plan** |
| `+ find_discount` | exists on the branch | `✓`, and the ghost is "on a branch" |

| Rule | Why |
|---|---|
| *not in the plan* is the important one: it is added to the task as a touch marked **found**, and it flags like any other | the plan was wrong, the agent adapted, and everyone else's flags are still true |
| an agent that knows it must leave the plan says so first: it adds the touch with a note | the honest path; *found* is the net under it |
| review is this table | you check a task by reading five rows, then the diff of the ones that surprise you |

## 8. Stored and computed

| Stored | Computed |
|---|---|
| a task: title, plan, parent, place, status, who, branch | children · the number `2.3` · progress |
| its touches | a parent's touches · ghosts and their state |
| needs given by hand or by an answer | needs from ghosts · waiting |
| answers | flags |
| notes, docs | as built · *found* touches |

A stored copy of anything on the right would be wrong after the next edit.

## 9. Where it lives

Decided only as far as the screens need. Detail comes when a mockup has been liked.

| Thing | Where |
|---|---|
| the plan: tasks, touches, needs, answers, notes, plan files | one git ref, `refs/vnoc/tasks`, outside every branch (K10). One folder per task, the parent written on the child |
| who sees it | every worktree of the clone at once. Other machines after a fetch |
| what is done | said per branch: `done on discount-codes at 3fa9c1e`. **Landed** when that commit is in the main branch |
| a node's docs | where they are today, with the code |
| how an agent reads and writes it | the CLI or an MCP tool: one task at a time, one level at a time (the drafts' "reveal on demand", kept) |

Next: [`02-screens.md`](02-screens.md)
