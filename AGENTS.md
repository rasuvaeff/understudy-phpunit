# AGENTS.md — understudy-phpunit

Guidance for AI agents working on this package. Read before changing code.

## What this is

The PHPUnit adapter of the understudy family — a thin layer over
`rasuvaeff/understudy` that ends every test with the library's bookkeeping
done for the user. It ships exactly one trait:

- `Rasuvaeff\Understudy\PhpUnit\UnderstudyPHPUnitIntegration` —
  verify-after-success via `assertPostConditions()`, unconditional reset in
  an `#[After]` hook, `#[Before]` guard over leaked contexts, strict stubs
  per test through the core `#[StrictStubs]` attribute (resolved by
  `StrictStubs::resolve()`), with `understudyStrictStubs()` as the
  project-wide fallback below it.

Everything algorithmic — doubles, expectations, matchers, verification — lives
in the core package; do not fix engine behaviour from here. The design plan
was retired from the monorepo once the adapter shipped; what it decided lives
in this file, the READMEs and the lifecycle table below.

## Golden rules

1. **Verification is mandatory.** Never claim "done" without a fresh green
   `composer build`. "Should work" does not count.
2. **No suppressions.** No `@psalm-suppress`, no baseline. Fix the root cause.
3. **The adapter adds no operations and no state.** Every doubling operation
   belongs to the core facade; the trait may only call `Understudy::verifyAll()`,
   `Understudy::reset()`, `Understudy::idle()` and `StrictStubs::resolve()`
   (core 1.2.0, the bridge contract for the attribute), read nothing internal, and
   keep no mutable fields. A change that grows either list is a design
   decision to be made in the core package first.
4. **Preserve the public contract.** Update README + tests with any API change.

## Commands

No PHP/Composer on the host — run in Docker via the `composer:2` image.

```bash
docker run --rm -v "$PWD":/app -w /app composer:2 composer build
docker run --rm -v "$PWD":/app -w /app composer:2 composer cs:fix
docker run --rm -v "$PWD":/app -w /app composer:2 composer psalm
docker run --rm -v "$PWD":/app -w /app composer:2 composer test
docker run --rm -v "$PWD":/app -w /app composer:2 composer test:integration
docker run --rm -v "$PWD":/app -w /app composer:2 composer release-check
```

Or with Make:

```bash
make build
make cs-fix
make psalm
make test
make test-coverage
make mutation
make release-check
```

`make test-coverage` and `make mutation` bootstrap `pcov` inside the
`composer:2` container because the base image has no coverage driver.

## Invariants & gotchas

- **The Pest fixture's path-repository pins move with every release.**
  `tests/Integration/Fixtures/Pest/composer.json` advertises this package and
  the engine at literal versions, because a path repository has none of its
  own, and it requires this package by a caret range. When either package's
  version or the engine constraint moves, those three numbers move with it —
  a path repository is canonical, so a stale pin does not fall back to
  Packagist, it makes the whole fixture unresolvable. Only the `Pest recipe`
  job installs it, so nothing else in CI notices.

- **The lifecycle table is the contract.** Passed body (i.e.
  `assertPostConditions()` reached) → verify; anything else → pass through
  untouched; always reset. The reset lives in `#[After]`, not in post-
  conditions, precisely because PHPUnit skips post-conditions after a failing
  body — that ordering IS why original failures are never masked.
- **`parent::assertPostConditions()` runs BEFORE verification.** A post-
  condition the user wrote is closer to the test body than this bookkeeping,
  so it must run at all and its failure must be the one reported. Verifying
  first meant an unmet expectation threw ahead of the parent chain and the
  user's post-conditions were silently skipped.
- **`addToAssertionCount(1)` lands before PHPUnit's own risky verdict, and
  that is load-bearing.** A test whose only check is an understudy expectation
  asserts nothing itself, and PHPUnit is strict about that by default. The
  trait's count reaches the runner in time, so such a test is not risky —
  where the Testo adapter, being outer to the equivalent decision, has to take
  the verdict back after the fact instead. Pinned by the
  `NoAssertionsOfItsOwn` fixture, control test included: without the control
  proving the strict setting is armed, the other half passing means nothing.
- **The integration suite is part of `composer build`.** It is the only place
  the PHPUnit process-isolation cell and the `addToAssertionCount(1)` contract
  are exercised against a real runner; a suite no gate runs is a suite that
  rots. `phpunit-versions` in CI pins each supported PHPUnit major separately,
  because `composer install` only ever resolves one of the three.
- **A verification failure must surface as an assertion failure**, wrapped in
  `AssertionFailedError` with the core's `VerificationFailed` as previous.
  Letting it propagate raw would report a broken expectation as an error and
  mislead the reader about what went wrong.
- **Trait-vs-class shadowing is silent in PHP**: a class method named
  `assertPostConditions()` wins over the trait's without any error. The README
  documents explicit alias composition for it; never "fix" this with tricks
  like method_exists probing at runtime. What the `#[After]` hook does instead
  is *notice*: a passing body with doubles whose post-conditions never set the
  `$understudyVerified` flag fails with the aliasing recipe. Detection, not
  a workaround — the trait's verification is still only reached by composing.
- **`TestStatus` is `@internal` to PHPUnit, and the `#[After]` hook reads it
  anyway** (`isSuccess()`/`isUnknown()`, through the public, final
  `TestCase::status()`): it is the only way to tell "the body passed and
  verification never ran" from "the body failed and PHPUnit already said so".
  `psalm.xml` suppresses `InternalMethod` for exactly those two methods; the
  table test on `UnverifiedRun` pins them across the supported majors.
- **`#[Before]`/`#[After]` hooks work from traits** — that is how the guard and
  the reset get invoked without the user writing anything. But
  `#[\Override]` on a class method overriding a *trait*-provided method is a
  fatal ("no matching parent"): PHP resolves `#[\Override]` against parents
  and interfaces only. Fixture subclasses override `understudyStrictStubs()`
  without the attribute, on purpose.
- **PHPUnit renamed its assertion counter** (`getNumAssertions()` →
  `numberOfAssertionsPerformed()`) between supported major versions. The unit
  tests use the NEW name, which is why the `PHPUnit ^11.5` matrix job exists:
  it is the one that would go red if the old name came back. The "+1
  assertion" contract is pinned twice over — there and in the integration
  fixtures, where real PHPUnit prints the counts and the summary line is
  asserted whole.
- **Integration fixtures are real Composer-independent projects**: each has
  its own `phpunit.xml` pointing at this package's `vendor/autoload.php`, and
  fixture classes autoload PSR-4 through the dev mappings of THIS package.
  That means fixture directories must be PascalCase matching their namespaces
  (`UnmetExpectation`, not `unmet-expectation`), or the subprocess cannot find
  the classes.
- **Process isolation re-runs the bootstrap per child process** — which is
  exactly what makes `bypassFinals()` work there, and exactly why the claim
  needs a dedicated fixture (`ProcessIsolation/`). Keep test-run history
  disabled through `runPhpunit()`'s version-selected CLI option: PHPUnit 11,
  12, and 13.0-13.2 use `--do-not-cache-result`; PHPUnit 13.3+ renamed it to
  `--do-not-record-test-run-history`. A shared `phpunit.xml` cannot name both.
  Enabling it lets result-cache writes go through our own `file://` stream
  wrapper and warn about unsupported locks.
- **Exit codes of the spawned phpunit differ by outcome** (failures → 1,
  errors → 2, success → 0); pin them per scenario rather than asserting
  "non-zero".
- Every unit-test class resets the context in `#[BeforeTest]`. The trait resets
  after each run, but our own suite runs under Testo without the trait — an
  assertion failing mid-scenario would otherwise leak state into the next.
- Code: `declare(strict_types=1)`, `final readonly class`, `#[\Override]`,
  explicit types, named arguments.
- `examples/` is part of the public contract: keep scripts runnable and update
  `examples/README.md` when example usage changes.
- **Every gate here reads the working tree; a consumer downloads
  `git archive`.** Between the two there is `export-ignore` and nothing else, so
  a file that should not ship reaches users without reddening anything. The
  `Consumer smoke` job installs a dist archive of the commit into a throwaway
  project, takes the engine from Packagist the way a user does, and drives the trait under a real `vendor/bin/phpunit` run.
  The script itself lives in the core repository (`understudy/bin/consumer-smoke`) —
  one copy, checked out by this workflow; run the whole family from local
  checkouts with `bin/understudy-consumer-smoke` in the workspace repository.
- **CI steps live in [`rasuvaeff/ci`](https://github.com/rasuvaeff/ci).** The
  workflows here keep the jobs, their names and the PHP matrix, and call
  `rasuvaeff/ci/<action>@v1`. Fix a step there, not here. Job names are
  required checks and `release.yml` looks them up: do not rename them. Any
  other `uses:` must reference a 40-char commit SHA with a `# vN` comment.
  Verify with `zizmor --persona=auditor .github/`.

## When you finish

- Update `README.md` **and `README.ru.md`** (both languages, same commit;
  and `examples/` if usage changed); update `CHANGELOG.md` when releasing.
- Re-run `composer build`; if the change affects public API or release safety,
  also run `make release-check`. Paste the output.
