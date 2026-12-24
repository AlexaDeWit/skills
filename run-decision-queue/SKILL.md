---
name: run-decision-queue
description: >-
  Run a ruling session whenever you hold more than one open point for the
  owner to rule on: plan open questions, audit findings, review findings,
  deferred items. Stage the points in a task list, raise one at a time with
  context, options, and one recommendation, and record each ruling in its
  durable home before you raise the next. Use it instead of sending the points
  as one list. Start it on your own initiative, without being asked, as soon as
  two or more points are pending, for example when several planning, audit, or
  review reports come back with open questions. Keep the queue moving while
  dispatched work runs in the background. The project's documents own where
  rulings are recorded.
---

# Run a decision queue

When more than one point waits on the owner, do not send them as a list. A list asks for many
rulings at once, and the owner must open other sources to make each one. Walk the points as a
queue: one item, one ruling, one record, then the next item.

The project's documents own where a ruling lives: the issue tracker, the label for an open
decision, a design record, a plan file. Read them before you raise the first item. Where this
skill and the project disagree, the project wins.

## When to start

Start the queue yourself. Do not wait for the owner to ask for it. Start it when two or more
points wait on the owner at the same time, for example:

- Several planning, audit, or review reports return, each with open questions.
- A status, resume, or orientation report ends with more than one decision for the owner.
- One plan carries several open questions.
- You are about to send a message that asks the owner more than one question.

A single open point needs no queue. Raise it directly, with the same four parts as a queue item
(section 3).

## 1. Stage the queue

- Collect every open point before you raise the first one.
- Put the queue in a task list. Use the harness's task tool when it has one. Otherwise use a file
  in your scratchpad. Never put the queue in an untracked file in the project's working tree.
- Order by dependency first: raise a point before the points its ruling decides. Then follow the
  owner's stated priority.
- Group by topic, so related rulings sit together.

## 2. Verify before you raise

Just before you raise an item, check it against live state:

- The issue or PR is still open.
- The claim still holds. The file and line you cite still say what you say they do.
- An earlier ruling has not already settled it.

Drop a stale item, or rewrite it to match what is true now.

## 3. Raise one item

Raise one item per message. Show its position, as "item 3 of 11", so the owner can see the size
of the queue. Never list the content of the other items in advance.

Each item carries four parts:

1. **The decision**, in one line.
2. **The context** the owner needs to rule without opening anything else: what the point is, why
   it matters now, and the evidence as `file:line` references or links.
3. **Two to four options**, each with its consequence.
4. **Exactly one recommendation**, marked clearly, with its reason.

```
Item 3 of 11: <the decision, in one line>

<Context: what it is, why it matters now, evidence as file:line or links.>

A. <option>. Consequence: <...>
B. <option>. Consequence: <...>

Recommendation: A. <reason>
```

- Do not bundle other considerations before the question. Ask one thing per item.
- You may offer minor defaults as one "accept these defaults" item, only when each default is
  truly minor. List every default in that item.
- Ask in prose, never with a structured question tool such as AskUserQuestion. End the message with
  the question, and wait for a typed answer. A dialog cuts the context that the owner needs, and its
  fixed options leave no room for a question back.

## 4. Record the ruling

- Record the ruling in its durable home before you raise the next item: the item's issue or PR,
  or a new issue when it has none.
- Record the owner's rationale. In a shared document or ticket, state it as facts in the document's
  own voice, with no quotation. Turn a general reason into the specific one, for example the failure
  modes themselves. Quotes stay in chat and in private notes.
- Never carry a ruling in chat across items.
- Update any plan or brief the ruling changes, and mark the item done in the task list.
- When the owner overrules your recommendation, record the ruling as given. Do not relitigate it.

## 5. Defer an item

When the owner defers an item, or it cannot be decided now, open a decision-tracking issue with
the project's label for open decisions (`needs-decision` or its equivalent). Put the options, the
context, and the consequences in the issue body in neutral terms. Post your recommendation as a
separate comment, so a reader can tell it apart from the neutral framing. Then raise the next
item.

## 6. Keep the queue moving while work runs

A ruling often unblocks work: an implementation, a filing, a verification. An item can also need
an investigation before the owner can rule on it, because the owner asks for an exploration or a
claim needs a check that takes more than a moment.

- Dispatch that work in the background, then raise the next item in the same turn. Do not pause
  the queue to wait for it.
- Mark an item that waits on an investigation as waiting in the task list. Move on to the next
  item that does not depend on it.
- Say in one line what you dispatched and what is still running, then raise the next item.
- When background work returns mid-queue, finish the current item first. Then raise the waiting
  item, and add any new points the work surfaced to the queue in dependency order.

## 7. The scope of a ruling

A ruling authorises exactly what it names. A generic "continue" or "carry on" does not approve
another open item or a pending plan. It does not lift a hold the owner placed.

## 8. Close the queue

When every item is ruled or deferred, send one short summary: each ruling in one line, with a link
to where it was recorded. An item still waiting on background work stays open in that summary,
with where its result will arrive. Then continue with the work the rulings unblocked, within the
scope they authorised.
