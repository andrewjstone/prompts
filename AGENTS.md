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

## Writing

### Use precise terms, not coined shorthand

In code comments and explanations, don't invent shorthand nouns such as
"shared lockers" or "unlockers". Say exactly who is doing what: "readers
holding a shared lock", "threads releasing the latch".
