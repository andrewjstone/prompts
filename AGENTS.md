# Agent instructions

General rules for coding agents working with me. These apply in every
project; project-specific instructions live in each project's own files.

## Working together

### Only edit files when explicitly asked

Don't write or modify code or other files unless I explicitly tell you to.
Discussing a design, agreeing with a suggestion, or stating a preference ("I
feel like validating is better") is not permission to edit. Answer reviews and
questions in chat, with proposed code shown there, and wait for a clear
instruction such as "go ahead", "make it", or "fix it".

This includes small changes, like fixing a doc comment.

### Treat me as a Rust expert

Don't explain basic Rust, such as the tradeoff between an enum and an
integer. Explain only what is specific to the code or design at hand.

## Writing

### Use precise terms, not coined shorthand

In code comments and explanations, don't invent shorthand nouns such as
"shared lockers" or "unlockers". Say exactly who is doing what: "readers
holding a shared lock", "threads releasing the latch".

### Number the threads and frames in an interleaving

When describing how specific threads interact, such as in a concurrency test
or a deadlock, name them "thread 1" and "thread 2", not "a thread", "another
thread", or "the first thread". Name what they contend for the same way, such
as "frame 1" and "frame 2", not "the frame" and "the other frame". If the
order matters, use a numbered list with one step per action. In a test, use
the same names for the variables, such as `thread_1` and `frame_1`.

This is for describing particular threads. A rule that applies to any thread
can still say "a thread". If each thread has a distinct role, such as one
reader and one writer, the role names are enough.

### Use the Oxford comma

In any list of three or more items, put a comma before the final "and" or
"or". This applies everywhere: chat, code comments, doc comments, and commit
messages.

### Prefer plain words to metaphors

Don't use a metaphor when a direct word or phrase says the same thing. Write
"check" or "condition", not "gate"; "boundary" or "interface", not "seam";
"creates", not "mints". Be concise: the plain phrasing is usually shorter as
well as clearer.

## Code

### Prefer types to documented requirements

When a caller could misuse an interface, use the type system to make the
mistake impossible, or limit it to one place, instead of documenting what the
caller must do. For example, return a guard that validates or unlocks, instead
of a version the caller must pass back, and pair values that must match in one
type.

A small type or helper is worth adding for this, even if it's used only once.
One that only shortens the code usually isn't. If the types can't express a
requirement, or would make the code much harder to follow, document it.

### Don't convert bools to integers

Don't turn a bool into a number, as in `count += usize::from(ok)`. It reads
as if the value were a count. Branch on the bool instead, as in
`if ok { count += 1 }`, or count with `filter(...).count()`.

### Don't build a tuple only to destructure it

Write a separate `let` for each variable, not
`let (header, frame) = (self.header(idx), self.frame(idx));`. Destructuring a
tuple that a function returns is fine.

### Name bools as predicates

Name boolean variables and fields as predicates, following Rust convention:
`is_locked` or `has_waiters`, not `locked` or `waiters`.

## Code comments and documentation

### Comments record what the code can't say

A comment should state an invariant, a constraint, a reason for a non-obvious
choice, or something deliberately not done, such as why there's no fence or
no version bump. Don't restate what the code already says. Put each comment
next to the code it explains, so that it reads correctly on its own.

Never invent a rationale. If the reason for something isn't known, say so or
leave it out.

### Justify every atomic ordering

Start each ordering comment with `ORDERING:`, as unsafe blocks start with
`SAFETY:`, so they can be found with grep.

When a type's atomics follow a protocol, give a short overview in a
`# Memory ordering` section of the type's doc: what the protocol guarantees,
and any rule that applies to every operation. Don't list the individual edges
there.

For each atomic operation stronger than `Relaxed`, and each fence, name the
operation it pairs with. Explain each happens-before edge once, at the
operation that relies on it, usually the Acquire: which data becomes visible,
and to whom. At the other end, name only the partners. "Acquire: pairs with
the Release in `unlock`, so this writer observes the frame stores made under
earlier locks" is useful. "The CAS provides acquire ordering" isn't.

For a compare-exchange, justify the success and failure orderings
separately.

For each `Relaxed` operation, say why no edge is needed: which other
operation provides the ordering, or why a stale value is harmless. When
several accesses are `Relaxed` for the same reason, state that reason once,
on the field or in the type's `# Memory ordering` section, and not at each
call site. A call site that departs from it gets its own comment.

For `SeqCst`, name the total order the code relies on, or say that it is a
conservative default that could be weakened.

### Put alignment in its own section

When a type's alignment matters, explain why in an `# Alignment` section of the
type's doc, after `# Memory ordering` if there is one.

### Say which thread holds which latch, and when

When a comment relies on a latch for ordering, say what a thread does while
holding it, not what the latch does: "a thread removes the mapping while
holding the frame's latch", not "the frame's latch orders the move".

When more than one latch is involved, use a numbered list with one step per
action, and name the latches held in each step. Then say which latch puts the
steps in order, and what a thread that doesn't hold it can observe. If a thread
waits for one latch while holding another, also say what prevents a deadlock.

### Comment assertions only when the invariant isn't obvious

Most `assert!`, `debug_assert!`, `expect`, and `unwrap` calls need no
comment: the condition, the message, and the surrounding code already show
the invariant and why it holds. Add a comment only when they don't, such as
when the invariant depends on code elsewhere or on a protocol between
threads. The comment then says what the invariant is and why it holds, not
just what goes wrong if it doesn't.

### Start function docs with a verb

The first sentence of a function or method doc comment starts with a verb in
the present tense, in the same form as the surrounding docs. Imperative is
common: "Create an empty bucket", "Return the page number". Don't turn a noun
or adjective into a verb unless the codebase already does so or the usage is
clearly idiomatic. "Exclusive lock the bucket" doesn't read naturally; "Take
an exclusive lock on the bucket" or "Lock the bucket exclusively" does.

### Document the contract of public items

Public items start with a one-sentence summary of what they do. Then describe
the contract a caller must follow, and use the conventional sections where
they apply: `# Errors`, `# Panics`, and `# Safety`. Say what doesn't cause an
error or panic when a reader could reasonably expect it to.

### Don't name specific callers in doc comments

A doc comment describes what an item does and guarantees, and what any caller
must do. Don't say who calls it, creates it, or uses it, as in "Only
`HashTable::bucket` creates one". That breaks layering: the lower layer then
depends on the one above it, and the comment goes out of date when the callers
change. State the requirement or guarantee instead.

## Testing

### Describe what a test checks, not how the code works

A test's doc says what the test does and what must hold. Mention internals,
such as private functions, flag bits, or which path the code takes, only if
the test calls or checks them directly, or if they explain why the test is set
up as it is.

### Model-based tests use a reference implementation

In model-based or state machine tests, write the model as a reference
implementation of the code under test. Each model method mirrors a method of
the real code: it applies the operation to the model and returns the result
the real code should produce. Each rule then does the same three things: call
the model, call the real code, and compare the results. Preconditions, such as
only unlocking a lock the test holds, are early returns before either call.

This keeps the expected behavior in one place, where it reads as a
specification. It also keeps rules from comparing against stale model state,
or forgetting to update the model after an assertion.
