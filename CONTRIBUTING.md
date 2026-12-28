# Contributing

Thanks for wanting to help. Bug reports, fixes, tests and ideas are all welcome.

This guide covers every repository here that doesn't have its own. If a repository's README says something different, go with the README.

## Getting started

- **Bugs:** open an issue with your version, the steps, what you expected and what happened.
- **Ideas and larger changes:** open an issue first, so we can agree on an approach before you put time into it.
- **Small fixes:** a pull request on its own is fine. For docs-only changes, start the title with `docs:` and the form skips the testing questions.
- **Security problems:** please use **Report a vulnerability** in the repository's Security tab, which keeps the report private.

## Testing

We look for tests that show both sides: what should fail does, and what should pass does. Include the ones that apply and mark the rest "n/a" with a short reason.

1. **Fails on the old code, passes on the new.** Run your new test on the code before and after your change. The first run should fail because of the bug itself.
2. **Rejects bad input.** Try input that is empty, malformed, out of range or too large. Check for the specific error, and that nothing was saved, sent or deleted.
3. **Catches a deliberate break.** Flip a condition or remove a check in your change, and confirm that a test fails. [cargo-mutants](https://mutants.rs), [Muter](https://github.com/muter-mutation-testing/muter), [Gremlins](https://github.com/go-gremlins/gremlins), [mutmut](https://mutmut.readthedocs.io) and [StrykerJS](https://stryker-mutator.io) can do this for you.
4. **Survives failures.** For changes that touch files, the network, a database or concurrency, simulate a full disk, a dropped connection, a crash or a retry. Existing data should come through intact.
5. **Leaves the rest working.** The full test suite and linter pass for every package in the repository, with no new warnings. If an existing test had to change, tell us why.

For a new feature, also test that it stays off when it should. For a performance change, include before and after numbers.

These cover every package. Use the repository's README if it gives different ones.

| Language | Tests | Linter and formatter |
| --- | --- | --- |
| Rust | `cargo test --workspace --all-features` | `cargo clippy --workspace --all-targets --all-features -- -D warnings` and `cargo fmt --all --check` |
| Swift | `swift test` | `swiftlint lint --strict` |
| Go | `go test ./...` | `go vet ./...` and `gofmt -l .` |

Plain `cargo test` can skip the other crates in a workspace, so please include `--workspace`.

<details>
<summary>Running a new test on the old code</summary>

Commit your work first. In a fork, replace `origin` with the remote for the original repository.

```bash
git fetch origin
before="$(mktemp -d)"    # a new folder, so nothing of yours is overwritten
git worktree add --detach "$before" "$(git merge-base origin/main HEAD)"
git -C "$before" checkout "$(git rev-parse HEAD)" -- path/to/new_test_file
(cd "$before" && your-test-command)    # should fail
your-test-command                      # should pass
git worktree remove --force "$before"
```

If the test is in the same file as the code, undo the fix by hand, run the test, then put the fix back.

</details>

## Code

- Give each file and module one job. Aim for 500 lines or fewer, and split before 750. A check stops files from passing 750 and keeps longer ones from growing.
- Keep functions short, and reuse existing code before adding a helper or dependency.
- Fix the cause in the simplest way that works.
- Handle errors, or pass them on with enough context to act on.
- Remove debug output, commented-out code and anything unused. Use comments to explain why.
- Write tests that give the same result every time, without real network calls, sleeps or a set order.
- Leave out secrets and personal data, and pin GitHub Actions to a full commit SHA.

## Adversarial review

Before a contributed change merges, someone who didn't write it tries to break it. You can get ahead of this by trying the three likeliest ways your change could fail and sharing what you found.

Reviewers look for:

- input, timing or ordering that the change doesn't handle
- access to data or actions that should be off limits
- other code, settings or saved data that relied on the old behavior
- tests that would still pass if the fix were wrong
- edits to tests, lint limits or workflows that make the checks easier to pass
- changes that the description doesn't mention

Each finding comes with steps to reproduce it. The author replies with a fix and a test, or with evidence that it can't happen. Reviewers share what they tried, even when nothing broke.

## Pull requests

- Keep each one to a single change. Around 100 changed lines is easy to review, and 1,000 is usually too many.
- Use a [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) title such as `fix: handle empty folders`.
- Update the docs when behavior changes.
- AI tools are welcome. Tell us which ones you used, read through the code yourself, and run the tests yourself.

The form groups your results into what should fail and what should pass, so a reviewer can follow them quickly. Give the command and the line of output that matters. A check confirms that the form is filled in and its box is ticked; please get it passing before the pull request merges. Drafts skip the form check, so open one any time you want early feedback or help with a test.

<details>
<summary>Example of a filled-in form</summary>

> **What changed and why:** Importing an empty folder crashed because the scanner read the first entry without checking. It now returns an empty list. Fixes #42.
>
> **Effect on existing users:** none
>
> ### Should fail, and does
>
> **New test on the old code:** `cargo test empty_folder` fails with `index out of bounds: the len is 0`
>
> **Bad input:** A missing folder and a file in place of a folder both return `NotAFolder`, and nothing is written.
>
> **Deliberate break:** I removed the empty check, and `empty_folder` failed.
>
> ### Should pass, and does
>
> **New test on the new code:** `cargo test empty_folder`, 1 passed
>
> **Forced failures:** I removed read permission partway through. The import stops and the old index is unchanged.
>
> **Full test suite and linter:** `cargo test --workspace --all-features`, 214 passed, 0 failed. Clippy and fmt are clean.
>
> ### Review
>
> **How I tried to break it:** A folder of 10,000 files, a symlink loop, and deleting the folder during the import. The loop hung, so I added a depth limit and a test.
>
> **Not tested:** network drives
>
> **AI tools used:** none

</details>

These are volunteer projects and replies can take a while. If a pull request goes quiet, a comment is a welcome nudge. Contributions are released under the repository's license.
