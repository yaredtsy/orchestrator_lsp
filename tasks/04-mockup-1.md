# 04 Mockup 1: read a plan

```
mockup 1
├── 1. the question, and what it is
├── 2. what works, what is a picture
├── 3. the window
├── 4. the fixture: tasks, touches, plan texts
├── 5. the frames to reach
└── 6. not to build
```

For whoever builds `tasks/mockup-1.html`. Read first: the [README](README.md) §2 (the picture), [`02-screens.md`](02-screens.md) §1 to §5.
[`01-model.md`](01-model.md) says what each word means.

## 1. The question

**Is a plan easier to understand as a tree and a blueprint than as a markdown file?** One moment in time, nothing moves, no agent runs.
If reading it is not pleasant, the rest of the feature does not matter.

One file, plain HTML, CSS and JS, codicons from the CDN. Start from [`../walkthrough/mockup.html`](../walkthrough/mockup.html): its VS Code
window, sidebar, canvas, bar, chips, cards, dock and colour variables. A task's context is built like the tour's; the dock sits where the
stage sits.

## 2. What works, what is a picture

| Works | A picture |
|---|---|
| the TASKS section: roots folded at load; unfold a level at a time; marks, counts, `! n`, `needs 1.2`, who has it | drag to reorder, `+` add, the hover `▶` (a message *"Copied: Work on task 2.3 of Add discount codes"*) |
| the filter: All · Mine (nothing: you have no tasks) · On the selected node · Waiting for me (the two flags and nothing else) | |
| select a task (click): the dock shows it; if its root is open on the canvas, its cards are full and the others dim | |
| open a root (double-click, `Enter`): its context, a chip on the bar, the blueprint; Main ⇄ task keeps both views | |
| the blueprint: file boxes, cards with role, kind, name, number, mark; ghosts dashed; read edges; `! 1` on a card | pan and zoom as the tour's map; no layout code: fixed positions |
| the dock for a leaf, for a parent (children as rows, counts), with tabs PLAN · NOTES | `✎ Edit plan` |
| the dock for a flag (02 §6): both sides, the five buttons | the buttons: a message *"Settling flags is mockup 2"* |
| ghosts in MAIN: dim italic rows with `planned` / `on a branch`; dashed cards; `▣ n` on real nodes with open tasks; `⋯ → Show Planned Nodes` on and off | |
| click a card in the blueprint: its leaf is selected in the tree and the dock | `↗` Go to Code |
| keys: `↑` `↓` in the tree, `→` `←` unfold and fold, `Enter` open, `Esc` close the task's context | |

## 3. The window

As the tour's mockup: activity bar, a 300 px sidebar, the canvas, the status bar. In the sidebar: MAIN's structure (a third), then TASKS
(unfolded, the rest), then TOURS folded to one line. The dock is 240 px, with a top edge that drags; `⌄` folds it to one line showing the
task's number, role, node and mark.

MAIN's structure shows `app/` with its files, `discounts.py` as a ghost file, and `tests/`. MAIN's canvas shows `app/` open with its
files as cards, `discounts.py` dashed.

## 4. The fixture

Minicart: `/Users/yared/Documents/Programing/ide/v-noc/examples/minicart/`. Nodes that exist are real; ghosts are below.

**Ghosts**

| Node | Kind | State |
|---|---|---|
| `app/discounts.py` | file | on a branch: `discount-codes` |
| `app/discounts.py::Discount` | class | on a branch: `discount-codes` |
| `app/discounts.py::find_discount` | function | planned |
| `tests/test_checkout.py::test_cancel_on_error` | function | planned (its file exists) |

**Root: Add discount codes** · agent A · worktree `discount-codes` · 1 of 7 leaves done · 2 flags

> A customer can type one discount code at checkout. A known code lowers the order's total by its percentage; an unknown code stops the
> order before anything is reserved or charged. The code is kept on the finished order.
>
> Three parts, in this order: where codes live, how one changes an order, how it is recorded. Money stays rounded to cents in one place,
> `OrderRequest.total`.

| # | Mark | Writes | Reads | Plan |
|---|---|---|---|---|
| **1** | `◐` | *Store and look up codes* | | Codes live in one new file, in memory, like the stock in `inventory.py`. No database in this step. |
| 1.1 | `✓` done on `discount-codes` | `+ app/discounts.py::Discount` | | A dataclass: `code`, `percent`. Nothing else: no expiry, no usage count yet. |
| 1.2 | `◐` agent A | `+ app/discounts.py::find_discount` | `Discount` | `find_discount(code)` returns the `Discount` or `None`. Codes are compared without case. A dict in the module holds two codes for the demo. |
| **2** | `○` | *Apply a discount* | | The request carries the code; the total knows about it; checkout refuses a code it cannot find. |
| 2.1 | `○` | `✎ app/models.py::OrderRequest` | | Add `code: str \| None = None`, last, so existing callers and tests keep working. |
| 2.2 | `⊘` needs 1.2 | `✎ app/models.py::OrderRequest.total` | `Discount`, `find_discount` | Take the percentage off before rounding. A code that is not found changes nothing here: refusing it is checkout's job (2.3). |
| 2.3 | `⊘` needs 1.2 · `! 1` | `✎ app/checkout.py::checkout_order` | `find_discount` | Look the code up before reserving stock. An unknown code is a `ValueError`, like "out of stock": nothing is reserved, nothing is charged. Do not compute the total here. |
| **3** | `○` | *Record it on the order* | | The finished order says which code was used, so a refund can be right later. |
| 3.1 | `○` | `✎ app/orders.py::CompletedOrder` | | Add `discount_code: str \| None`. |
| 3.2 | `○` | `✎ app/orders.py::create_order` | `OrderRequest` | Copy the code from the request. The total is already the lowered one. |

Notes on 1.1 (the NOTES tab), from agent A: *Changed: new file app/discounts.py with Discount. Left out: validation of percent (0 to 100).
Unexpected: nothing.*

**Root: Give the stock back on any payment error** · agent B · worktree `fix-stock-leak` · 1 of 3 · 2 flags

> `checkout_order` gives the reserved units back only when the payment times out. Any other error from the payment leaves them reserved
> for ever. Catch every error, give the stock back, and raise it again. Add a test that fails today.

| # | Mark | Writes | Reads | Plan |
|---|---|---|---|---|
| B.1 | `◐` agent B · `! 1` | `✎ app/checkout.py::checkout_order` | `charge_payment` | Catch `Exception`, not only `TimeoutError`; call `cancel_checkout`; raise again. Keep the order of the steps. |
| B.2 | `✓` done on `fix-stock-leak` · `! 1` | `✎ app/payments.py::retry_charge` | `OrderRequest.total` | Wait a little longer before each new attempt. Still two attempts. |
| B.3 | `○` | `+ tests/test_checkout.py::test_cancel_on_error` | `checkout_order` | A payment that raises `RuntimeError`: the stock must be what it was before. |

**Root: Clean up logging** · agent C · `◇ proposed` · folded; unfolding shows four leaves with titles only. Its dock is 02 §8, the buttons a
picture.

**Flags**

| # | Kind | On | Between | Shown |
|---|---|---|---|---|
| F1 | both change it | `checkout_order` | 2.3 and B.1 | `! 1` on both leaves, on the card, in both roots' counts |
| F2 | read while changed | `OrderRequest.total` | B.2 reads, 2.2 changes | `! 1` on both leaves and the card; in its dock **No effect** is the first button |

## 5. The frames to reach

| Frame | How |
|---|---|
| three roots, folded, with counts and `!` | load |
| a root unfolded two levels: leaves with role and node | click the chevrons |
| the blueprint of *Add discount codes*, all cards full | double-click the root |
| child 2 selected: its three cards full, the others dim; the dock shows the parent | click `2` in the tree |
| leaf 2.3 in the dock: plan, touches with the ghost, needs 1.2, the flag | click `2.3`, or its card |
| the ghost: `find_discount` among 2.3's touches **and** 1.2 among its needs | the same dock |
| the flag F1 in the dock, both sides readable | `! 1` on `checkout_order` |
| agent B's blueprint, with `checkout_order` and `OrderRequest.total` flagged from the other side | open the second root |
| ghosts in MAIN: `discounts.py` and its two nodes in the structure and on the canvas; switched off and on | the Main chip; `⋯` |
| *On the selected node* for `checkout_order`: 2.3 and B.1, and the proposed leaf | select it in MAIN, the filter |
| the dock folded: the blueprint alone | `⌄` |

## 6. Not to build

- Settling a flag, approving a plan, agents doing anything, review: mockups 2 and 3.
- Creating or editing tasks. This one is for reading.
- A layout engine, real markdown rendering beyond bold and `code`.

After trying it, the things to tell me: where you looked first, what you could not find, and whether you ever wanted the markdown file
instead.

Back: [`README.md`](README.md)
