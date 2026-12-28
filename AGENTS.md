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

### Don't convert bools to integers

Don't turn a bool into a number, as in `count += usize::from(ok)`. It reads
as if the value were a count. Branch on the bool instead, as in
`if ok { count += 1 }`, or count with `filter(...).count()`.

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

When a type's atomics follow a protocol, describe it once in a
`# Memory ordering` section of the type's doc. List each happens-before edge:
the operations that pair, the data the edge makes visible, and what a thread
may assume afterward. Also list the accesses that are `Relaxed`, and why. The
comment at each operation then names its partner and refers to the section.

For each atomic operation stronger than `Relaxed`, and each fence, name the
happens-before edge it creates: which operation it pairs with, which data
becomes visible, and to whom. "Release: pairs with the Acquire in
`try_lock`, so the next writer observes the frame stores made under this
lock" is useful. "The CAS provides acquire ordering" isn't.

For a compare-exchange, justify the success and failure orderings
separately.

For each `Relaxed` operation, say why no edge is needed: which other
operation provides the ordering, or why a stale value is harmless. When
several accesses are `Relaxed` for the same reason, state that reason once,
on the field or in the type's `# Memory ordering` section, and not at each
call site. A call site that departs from it gets its own comment.

For `SeqCst`, name the total order the code relies on, or say that it is a
conservative default that could be weakened.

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

## Testing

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
