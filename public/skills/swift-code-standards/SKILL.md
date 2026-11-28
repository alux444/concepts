---
name: swift-code-standards
description: Write or review modular Swift apps with explicit access control, type-safe boundaries, and protocol-based dependency injection. Use for Swift or iOS implementation, refactoring, or code review.
---

# Swift code standards

## iOS modularization

- Split the app into framework modules by responsibility (`Core`, `Networking`, `DesignSystem`, `FeatureHome`, etc.) — never one monolithic target
- Each module's public API is exactly what's marked `public`/`open` — default to `internal`, leak nothing else
- Dependencies point one direction only, toward `Core` — features never import each other
- Only the app target (composition root) knows concrete implementations — everything else depends on protocols

## Type safety

- NEVER use `Any`/`AnyObject` to bridge modules — define a shared `protocol` or type in `Core` instead
- No force-casts (`as!`) or force-unwraps (`!`) across module boundaries — use `as?` + `guard`
- Prefer `struct` over `class` for shared models unless reference semantics are required
- Eliminate invalid states with types, not comments — use `Optional`, `Result`, or `enum` with associated values, not `nil`/`-1` + a comment
- Use `map`, `filter`, `compactMap`, `reduce`, `first(where:)` over manual loops

## Functions

- Treat ~50 lines as a rough function limit. Readability matters more than line counting.
- Extract helpers aggressively ("wishful thinking" style)
- Each function does ONE thing
- Accept dependencies via initializer params — never `.shared` singletons inside a module
- Use factory types when implementation choice depends on runtime context

## Control flow

- `guard` at the top, happy path at the bottom
- No nested if/else — invert and return early
- No else after a return
- No if/else or switch chains to pick an implementation — use a protocol + multiple conformances, inject the right one

## Naming

- NEVER abbreviate — `networkClient` not `netClt`
- Units in names — `timeoutMs`, `cacheExpiryMinutes`
- Magic values → named constants, or better, an `enum` instead of raw `Int`/`String`
- Complex conditions become named `let`s or functions

## Style

- `let` by default, `var` only when mutation required
- Access control is deliberate — don't leave things `public` (or default-visible) by accident
- NEVER bundle helpers into `Utils.swift`/`Extensions.swift` — sort into the module/type they relate to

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

- Don't explain how code works — improve the code instead
- Complex conditions get extracted, not commented
- Exceptions: unsafe/perf hacks, links to algorithms implemented
- `///` doc comments on `public` API only — document usage/behavior/errors, not internals

## Dependency injection

- Constructor injection over singletons/global imports
- One protocol per external boundary (wrap third-party SDKs in your own `Core` protocol)
- Composition at the entry point only
- No module knows who imports it
- Protocols shaped by the consumer's needs, not the implementer's
- Inject fakes in tests — mocking imports is a signal to extract + inject instead

## Commits and pull requests

- Ship one buildable logical change per commit and one complete, verifiable
  outcome per PR, including stacked PRs.
- Introduce a model, module, or protocol with its first real consumer. Wire a
  new protocol implementation into a working app path in the same change.
- Keep the contract, first caller, and relevant checks together so the change
  can be cherry-picked onto a compatible base. Name any prerequisite and merge
  order in a stacked PR.
- Keep behavior changes and unrelated refactors in separate commits.
