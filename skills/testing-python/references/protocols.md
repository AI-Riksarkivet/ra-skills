# Model-checking a protocol

For a design where the order of steps between actors decides the outcome: several writers on one
state, a lease or claim that expires and is taken over, a retry, an action that costs to do twice. A
test runs the interleavings the scheduler happens to produce; a model checker runs every interleaving
of a small model. Check the design before writing the code.

## 1. Model the design

Write down the state, each actor's steps as atomic actions, and the **invariants**: what holds in every
reachable state. Keep the model small: two or three actors and a bound on every counter reach the
interleavings that break a design.

The example: a claim with an expiry guards a store. The lock hands each new claim the next number, its
**fencing token**. The actions are `acquire` (a free claim goes to a client, with the next token),
`expire` (the claim frees; its holder is not told and keeps its token) and `write` (a client writes
with the token it holds). The invariant: the last write the store accepted carries the highest token it
has accepted, so a holder whose claim was taken over changes nothing.

## 2. Check every interleaving

- **TLA+ with TLC**: the spec in `<Spec>.tla`, the model in `<Spec>.cfg` (`SPECIFICATION Spec`,
  `CONSTANT …`, `INVARIANT …`), then `java -jar tla2tools.jar -config <Spec>.cfg <Spec>.tla` on Java 11+.
  The command and the keywords are read from TLC's documentation (docs.tlapl.us, learntla.com,
  2026-12-20) and were not run here.
- **A breadth-first search in plain Python** for a model this small: a state is a tuple, each action a
  function from a state to its successors, the search keeps a `seen` set and each state's predecessor,
  and asserts every invariant on every state it reaches. The predecessors are the failing trace.

## 3. Prove the checker can fail

Break the design on purpose and run the checker again. It must report the break with a trace; a
checker that stays green on a broken design checks nothing (`../SKILL.md` § The red check, for a model).

The example with the store's token comparison removed fails in five steps: `acquire a`, `expire`,
`acquire b`, `write b` (token 2), `write a` (token 1). With the comparison (the store refuses a token
lower than one it has accepted) all 81 states of two clients and three tokens hold the invariant
(measured with the Python search, 2026-12-20).

## 4. Read the rules back

State each action and invariant in plain words to whoever owns the design, and have them confirm it
is the design. A model of a different protocol passes just as green.

## 5. Carry the invariants into the code

The checker knows nothing of the code. Each invariant becomes a check the code runs: a conditional
write the store itself refuses (the token comparison in the `UPDATE`'s `WHERE`), an assertion, or a
property test (`writing-python` → `references/testing.md` § Property tests). Hypothesis'
`hypothesis.stateful.RuleBasedStateMachine` drives the real code through generated action sequences,
with each action a `@rule` and each invariant an `@invariant` (names confirmed on hypothesis 6.177.1).

Done when: the checker is green on the design and red on the broken one, the owner confirmed the
rules read back, and every invariant names the check in the code that holds it.
