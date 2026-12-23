# AI Native Repository Template

A small starter for teams that work with coding agents. It gives contributors one command to verify changes and two prompts for handing work to a reviewer. The project can use any language.

## Start a project

**ZIP download:** Extract the archive outside any existing Git repository. Open the extracted folder containing this README, keep the hidden `.github` directory, and run `git init` followed by `make ci`. Skip the copy commands below.

**Git checkout:** From the root of a checkout with a commit, copy the tracked files into a new sibling repository. This includes the hidden GitHub workflow.

```sh
mkdir ../greeting-cli
git archive HEAD | tar -x -C ../greeting-cli
cd ../greeting-cli
git init
make ci
```

The starter command prints a setup reminder and exits successfully without running tests. Connect your test command below before treating a green CI result as test evidence. Keep the license notice, replace this README with your project's own, and use [AGENTS.md](AGENTS.md) to tell contributors how to work and verify changes.

## Connect project tests

For example, build a shell CLI that greets the person named on the command line:

```sh
mkdir -p tests
cat > greet.sh <<'SCRIPT'
printf 'Hello, %s!\n' "${1:-world}"
SCRIPT
cat > tests/test-greet.sh <<'SCRIPT'
set -eu
actual=$(sh greet.sh Ada)
test "$actual" = 'Hello, Ada!'
printf '%s\n' 'Greeting test passed.'
SCRIPT
```

Replace the placeholder recipe under `ci:` in [Makefile](Makefile) with one tab-indented line that runs `sh tests/test-greet.sh`. Run `make ci` again. You should see `Greeting test passed.` Change `Hello` to `Hi` in `greet.sh` and run the same command to see it fail, then restore the greeting.

For an existing project, put its actual test command in the recipe. Set up any runtime and dependencies the command needs in [the GitHub workflow](.github/workflows/ci.yml) before its `make ci` step. GitHub runs that command on every push and pull request, including changes that mix documentation with code or repository rules. For a README-only review, focus on the updated text and examples while CI runs as usual.
