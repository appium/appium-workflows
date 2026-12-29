# Pull request self-review

For contributors to Appium repositories and their AI coding agents. Run it before opening a pull
request, and again before pushing changes to an open one. For a small follow-up push, review only
the new changes. Typo fixes and clean rebases need no new review.

It improves the quality of pull requests and shortens the time maintainers need to merge them.

## Process

1. Take the diff from the merge base with the PR's target branch in the upstream repository, not in
   a fork. Include changes which are not committed yet.
2. Review with fresh eyes: use a new session or subagent that gets the diff and the PR description,
   but not the reasoning behind the change. If you cannot, review the diff yourself and say so in
   the PR description.
3. Go through the sections below one at a time. Separate passes find different problems.
4. Confirm each finding in the code. Keep a bug only if you can name a concrete failing scenario,
   and a rule violation only if you can point to the rule and the line.
5. Fix the findings. Review again only after fixing a `major` or `critical` one, three rounds at
   most, and tell the new reviewer which findings were dismissed. List findings above `nit` which
   stay open in the PR description.
6. Make sure the CLA is signed, the branch is rebased on the latest target branch, and lint, format
   and tests pass.
7. Confirm in one line of the PR description that this self-review was done. Do not add the line
   if it was not.

When addressing review comments, check that each one is right before changing code, and look for
the same problem elsewhere in the diff.

## Correctness

- Features and fixes in Appium drivers, or in any component which deals with devices, operating
  systems, or the apps and shells they run (browsers, web views, terminals and so on), must be
  verified on a device, emulator or simulator of the affected OS, with the affected app or shell.
  Name the device, the OS version and the app or shell version in the PR description. PRs without
  this verification will most likely be rejected. If you cannot verify, write "not verified" and
  why. Never report a verification which did not happen.
- Bug fixes: run the same reproduction steps on the base and PR revisions under the same
  conditions. State which revisions were tested and what happened on each, also when the problem
  could not be reproduced.
- Edge cases of new logic: empty, missing, `null`, zero, repeated and unexpected input.
- Changed conditions, regular expressions and type checks: what was accepted or rejected before
  and is not now?
- Partial failure: what is left running, cached or open when a step throws, times out or is aborted?
  Do not release what the code did not create.
- Errors are not swallowed or masked: throw or log them, and do not let a cleanup error replace
  the original one.
- Concurrency and lifecycle: late events from a replaced instance, caches which are not reset, sibling
  tasks that keep running after one fails, inner timeouts which do not fit the outer one.
- After an async operation, check that the session still owns a resource before changing or
  releasing it. A replacement session may have claimed it meanwhile.
- Siblings: other platforms (including tvOS, watchOS and Windows), older OS and driver versions, and
  other callers of the same code.

## Security

- Injection, path traversal, symlinks, unsafe deserialization, SSRF, open redirects.
- Secrets in code, logs or error messages; unsafe defaults; disabled certificate checks.
- New dependencies and install scripts; CI changes which widen permissions.
- Commands which run host or device commands, access host files or expose logs or screens are gated
  behind a named insecure feature (`assertFeatureEnabled`) where appropriate.

## Performance

- Repeated file, network or process calls which could be batched or cached.
- Blocking calls on async paths; unbounded memory, buffers, output or concurrency.
- Leaked listeners, timers, handles and processes.

## External contracts

- Check every API, CLI, protocol, file format and dependency the change relies on against its
  published source or documentation, for the versions the project supports. Do not guess.
- Check code in other repositories at their latest default branch.
- If the change needs another package's release, raise its minimum version and state the merge
  order.

## Design

- Break complex changes into several PRs. A single PR should ideally stay below 1000 lines of
  code, tests excluded.
- Keep unrelated changes out of the PR.
- Be very careful when changing public APIs, and keep changes backward compatible. Breaking changes
  (removed or renamed public API, changed signatures, defaults, behavior, formats or minimum
  versions) will most likely be rejected unless there is a major reason for them. Such a PR must be
  explicitly marked as breaking, following [Conventional Commits](https://www.conventionalcommits.org):
  `!` in the title and a `BREAKING CHANGE:` footer with the migration path, both in the PR
  description and in a commit message. Squash merges keep commit messages, not the description, and
  `!` alone does not trigger a major release in every Appium repository.
- Add public APIs with care: make a symbol public or exported only if it is really going to be used
  externally.
- Give symbols, properties and methods the minimum visibility which works. Use in tests is no reason
  to widen it: tests have other ways to reach them, such as `obj['member']` in TypeScript.
- `@internal` is fine for what other code of the same package needs, for example to build mixins.
- Do not mutate another object's properties directly: prefer getters and setters. Make properties
  `readonly` or `final` where possible.
- Code is organized by domain, with a clear interface around each one. Callers do not reach into
  its internals.
- Related single-purpose functions, such as those sharing state or arguments, are combined into a
  class.
- Each function, class and module has a single responsibility.
- YAGNI: no options, abstractions or extension points which nothing needs yet.
- Low-level modules do not import high-level ones; no new import cycles. Follow the repository's
  architecture rules.
- Generic code (bootstrap, dispatcher, base class, shared helper) holds no knowledge of one feature.
- Do not copy logic, constants or test setup: extract a shared helper.
- Where possible, reuse the utility packages of the Appium organization, such as `@appium/support`,
  `teen_process` and `asyncbox`, instead of writing local helpers which duplicate them.
- Add a new third-party dependency only if it is really necessary: prefer a tiny local helper over
  a small package. Make sure the package is safe, properly maintained and has as few dependencies
  of its own as possible.
- Prefer async APIs over sync ones.
- Avoid magic numbers and strings: give them names, and put those shared across the code into
  constants. Make timeouts which users may need to tune configurable.
- Methods stay readable: split those of 60 lines or more.
- Members are ordered public, protected, private, unless the file does otherwise.
- Module-private functions go below exported ones. Function names start with a verb.
- New and changed exported symbols have doc comments.

## Tests

- Focus on unit tests. Integration and end-to-end tests are expensive: add them with care, to not
  inflate CI duration. Keep them concise and do not duplicate what other tests already cover.
- Each fix or behavior has a test which fails if the change is removed.
- Tests cover failure and edge paths, not only the happy path.
- Fakes resemble the real thing closely enough to reach the new code, not just a fallback.
- Tests do not depend on exact error messages, real sleeps or microtask counts.
- New tests pass both alone and with the whole suite, and do not depend on state left by others.

## Docs and description

- Documentation, comments, error messages and the PR description say exactly what the code does:
  no broader claims, and no statements which are false for older supported versions.
- Comments made outdated by the change are updated.
- Every new capability, setting, argument or command is documented in the user docs.
- Comments, doc comments and the PR description are short.
- Describe the observed symptom. Label an unconfirmed root cause as a hypothesis, both in code
  comments and in the PR description.
- Report only checks which actually ran. Tell mocked results apart from device verification, and
  say what remains untested.

## Severity

| Level      | Meaning                                                                      |
| ---------- | ---------------------------------------------------------------------------- |
| `critical` | Data loss, security hole, crash, broken core behavior, undeclared break      |
| `major`    | Bug or regression in a realistic scenario                                    |
| `minor`    | Edge case, weak error handling, missing test or documentation                |
| `nit`      | Naming, style, optional polish                                               |

Pick the level by impact. A problem which predates the change but limits it is worth mentioning.
