# Auto-merge rules: reactiveSWR

An automated merge check reads this file from the base branch of a pull request and says whether the
PR could merge without a maintainer. It runs in shadow mode: it reports a verdict and merges nothing.
A maintainer merges every PR.

A merge to main runs CI and publishes nothing. Publishing to npm takes a `vX.Y.Z` tag pushed by a
maintainer, so there is a manual step between a merge and users. Small changes to tested source are
allowed for that reason.

## What a passing verdict requires

- Every required check concluded `success` on the PR head. `neutral` and `skipped` do not count.
- At most 200 changed lines and 8 files.
- Every file is in `allow_paths` and none is in `deny_paths`. `.github/**`, `CLAUDE*.md`,
  `AGENTS*.md` and `.claude/**` are always denied.
- None of the `deny_kinds` applies, and the PR body has a `Refs #n` to an issue labelled `agent`.

```yaml
max_changed_lines: 200  # small enough to read in one sitting
max_changed_files: 8  # keeps a PR to one focused change
required_checks:
  - "test"  # lint, typecheck, bun test, package build and a Next.js build
allow_paths:
  - "src/**"  # library source and its tests in src/__tests__
  - "docs/**"  # API reference and spec
  - "README.md"  # root readme
deny_paths:
  - "src/{index,schema}.ts"  # package entry points
  - "src/{server,testing}/index.ts"  # package entry points
  - "src/types.ts"  # public types
  - "src/hooks/useSSEStream.ts"  # defines two more public types
  - "src/server/adapters/**"  # talks to users' databases; tests use fakes
  - "scripts/**"  # checks on the built package
  - "fixtures/**"  # the app CI uses to test the package
  - "{package.json,bun.lock,biome.json}"  # version, exports, dependencies and lint rules
  - "tsconfig*.json"  # compiler and emit settings
  - "CHANGELOG.md"  # release history
  - "**/.env*"  # secrets
  - "**/CLAUDE*.md"  # agent instructions, root or nested
  - "**/AGENTS*.md"  # agent instructions, root or nested
  - "**/.claude/**"  # agent settings, root or nested
  - "**/{SKILL,GEMINI}.md"  # other agent instruction files
  - "AUTO_MERGE.md"  # a PR must not loosen the rules it is judged by
deny_kinds:
  - new_or_bumped_dependency  # any package.json or lockfile change
  - test_deleted_skipped_or_loosened  # deleted test, added skip/only, or fewer assertion lines
  - expected_value_edited  # a removed or edited assertion line in a test file
  - route_action_added_or_changed
  - missing_issue_reference  # PR body must say Refs #n to an issue labelled agent
```
