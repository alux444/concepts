---
name: typescript-code-standards
description: Write or review TypeScript with strict types, clear control flow, dependency injection, and focused modules. Use for TypeScript implementation, refactoring, or code review.
---

# TypeScript code standards

## Type safety

- NEVER use any — use unknown, proper interfaces, or generics instead
- NEVER use enums - use plain `as const` objects with a type helper into a union type
- Strict mode always — no @ts-ignore, no @ts-expect-error
- Prefer interface over type for object shapes
- All function parameters and return types must be explicitly typed
- Define interfaces for external dependencies (databases, APIs, file systems, third-party
  libraries) — never depend on concrete implementations directly
- Use types to eliminate invalid states — don't use -1 or null with a comment explaining what it
  means. Use T | undefined, union types, or tagged unions so the compiler enforces correctness
  instead of a comment.
- Use map, filter, find, some, every, flatMap for all collection work.
- Prefer chained methods over manual loops - they read like a description of the transformation.

## Functions

- Treat ~50 lines as a rough function limit. Readability matters more than line counting.
- Extract helpers around meaningful responsibilities, not merely to shorten a function.
  Keep straightforward steps together when extra indirection would make the flow harder to read.
- Each function does ONE thing
- Accept dependencies as parameters — functions should receive what they need, not construct or
  import it themselves
- Use factory functions when dependency selection depends on runtime context (user config,
  environment, file type, etc.)

## State and React

- Prefer reducers or state machines for state with related transitions, multiple phases,
  or rules that must stay consistent. Use simple local state for straightforward cases.
- Model states and events with explicit types; use tagged unions where they prevent invalid
  combinations. Keep transitions pure and deterministic so they can be tested without React.
- Keep components focused on rendering, accessibility, and wiring events. Put nontrivial
  state transitions and business rules in framework-independent state code.
- Keep side effects such as persistence, network calls, and timers outside reducers and
  state machines. Represent pending, success, and failure explicitly where needed; publish
  durable changes as committed only after the required save succeeds.
- Test meaningful transitions and edge cases directly without rendering components;
  test the React integration where the wiring or user-visible behavior needs coverage.

## Hooks and returned actions

- Give hooks that return state and actions a named interface instead of an inline object
  return type. Keep each action's parameters and return type explicit.
- Define nontrivial actions as named functions inside the hook, then return a compact
  object such as `return { failure, select }`. Avoid burying control flow inside returned
  object methods.
- Keep each action readable from top to bottom: resolve current state, validate the action,
  persist the change, then publish success. For durable local state, publish the committed
  state only after the required save succeeds. Keep pending feedback separate from success.
- Name meaningful intermediate values and decisions, such as `currentSession`,
  `nextSession`, `selectionLocked`, and `selectionChanged`. Avoid compound expressions
  passed directly as boolean arguments when a name would explain their purpose.
- Destructure dependencies and repeatedly used identifiers near the top of the hook.
  Use descriptive aliases where needed, such as `id: sessionId`.

## Control flow

- Early returns only — guard clause at the top, happy path at the bottom
- No nested if/else chains — invert conditions and return early
- No else after a return
- No if/else chains for selecting implementations — use an interface with multiple implementations
  and inject the right one

## Naming

- NEVER abbreviate variable names. userMessage not usrMsg.
- Use units only where relevant (timeoutMs, fileSizeBytes)
- Extract magic values into named constants — if (status === MESSAGE_SENT) not if (status === 5)
- Complex conditions become named variables or functions — if a condition needs explanation, give
  it a name: const isEligibleForDiscount = ... or extract to isEligibleForDiscount()
- Code should read like prose — if you feel the urge to add a comment, rename things until the
  code says it itself

## Style

- const by default, let only when mutation is required. Never var.
- Destructure parameters and objects
- Named exports only — no default exports (except route files for Express)
- NEVER make bundles of utils. Sort them into their own relevant modules / move into relevant
  class / make a new class if needed.

## Readability and whitespace

Assume a human will read and review every change. Format code to reveal its
structure, not to minimise line count.

- Use one blank line between meaningful steps, such as resolving state, validating,
  persisting, and publishing the result. Keep closely related statements together;
  do not separate every line or use repeated blank lines.
- Separate declarations and functions so their boundaries are easy to scan. Within
  a function, group values by the step they support rather than by syntax alone.
- Break long expressions, call arguments, object literals, and method chains across
  lines when that makes their structure clearer. Keep short, simple expressions
  compact; avoid dense one-liners containing multiple decisions or side effects.
- Use consistent indentation and spaces around operators and after commas, following
  the project's formatter and language conventions. Avoid manual column alignment
  or whitespace that fights the formatter.
- Read the diff from top to bottom: the steps and relationships should be apparent
  without narration comments or unnecessary helper functions.

## Comments

- Don't write comments — improve the code instead
- If a condition is complex enough to need a comment, extract it into a named variable or function
- If a value needs a comment to explain what it represents, make it a named constant or a type
- Exceptions: performance hacks that would look wrong without context, links to algorithms or
  papers the code implements
- API documentation is not a comment — document public interfaces, expected behavior, and error
  conditions with JSDoc. This describes how to use the code, not how it works internally.

## Dependency injection

- Constructor/parameter injection over global imports — pass dependencies in, don't reach out for
  them
- One interface per external boundary — wrap third-party libraries and external services behind
  your own interfaces
- Composition at the entry point — wire up all dependencies in one place (factory or main), not
  scattered across the codebase
- No dependency knows who uses it — implementations should never reference the code that injects
  them
- Inject fakes in tests — if testing requires hacking around private state or mocking imports,
  that's a signal to extract and inject instead
- Interfaces should be driven by the consumer, not the implementation — define what the caller
  needs, not what the dependency happens to offer

## Commits and pull requests

- Ship one buildable logical change per commit and one complete, verifiable
  outcome per PR, including stacked PRs.
- Introduce a model, interface, or type with its first real use in the same
  change. Apply it at a boundary such as a parser, adapter, or state transition
  so a reviewer can trace the data and what the type guarantees.
- Split by working path. Keep the contract, first caller, and relevant checks
  together so the change can be cherry-picked onto a compatible base.
- Keep behavior changes and unrelated refactors in separate commits. Name any
  prerequisite and merge order in a stacked PR.
