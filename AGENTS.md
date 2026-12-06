# Puppet module

This file is shared by every `puppet-*` module and synced from [mindhivenz/msync](https://github.com/mindhivenz/msync). Change it there, not here.

The module is managed with [jig](https://github.com/voxpupuli/jig) (`jig.toml` beside `metadata.json`). Checks and jig both run inside the [VoxBox](https://github.com/voxpupuli/container-voxbox) container through `scripts/voxbox.sh`, pinned to the image CI uses, so the host needs only Docker. Host Ruby and host jig are not used.

**Creating a module, or changing its GitHub access:** follow the Confluence page [Puppet module dev](https://mindhive-global.atlassian.net/wiki/x/sgAdLQ) first, including its once-only Publishing steps. A missed step surfaces only on the Puppet server, where every control-repo environment using the module fails to compile.

## Setup

At the start of every session, check that this clone is set up. If `git config core.hooksPath` doesn't print `.githooks`, set it up:

```sh
git config core.hooksPath .githooks
scripts/voxbox.sh fixtures:prep
```

The first line turns on the git hooks, which msync can't do because it can't set git config. The second installs the fixtures into `spec/fixtures/modules/`, because the hooks only reinstall them when `.fixtures.yml` changes. Every clone needs this once, so tell the person you're working with when you set one up.

## Checking changes

After any change, validate, lint, rubocop and spec must all pass. A failure is blocking. CI runs the same four on every push and pull request.

Run them with `scripts/voxbox.sh`, which runs the container with `VOXBOX_IMAGE` from `.github/workflows/ci.yml`, the single source of truth for the image. Its entrypoint is `rake`, as in CI, so any rake task works, such as `lint_fix` or `rubocop:autocorrect`. Drop `SPEC` to run every spec:

```sh
scripts/voxbox.sh validate lint rubocop
SPEC=spec/classes/<name>_spec.rb scripts/voxbox.sh fixtures:prep spec:standalone
```

* Use `fixtures:prep spec:standalone` rather than `spec`, which deletes the fixtures after a passing run (see Fixtures). CI runs `spec`.
* The script lets the container clone private `mindhivenz` fixtures with your `gh` token, as CI does with its App token.

Spec both sides of every downtime gate. With puppet-datadog as a fixture, turn off the Datadog lookup in `pre_condition`, then set the fact `downtime: 'true'` (or the component's key) in the in-downtime context:

```puppet
class { 'datadog::downtime':
  mode                => never,
  unattended_upgrades => false,
}
```

## Releasing

A change to what the module does on a host is done only once it is a release: the commit that makes the change also bumps `version` in `metadata.json` and adds its `CHANGELOG.md` entry. Control repos pin modules by git tag, so an unreleased change never reaches a host.

| Change | Bump |
| --- | --- |
| Removes or renames a parameter, class or fact, or changes a default in a way that alters hosts | major |
| Adds a feature, parameter, fact or check | minor |
| Fixes a bug | patch |
| Touches only docs, CI or msync-synced files | none, and no tag |

1. Bump `version` in `metadata.json`. If the change needs a newer dependency, raise its range in `metadata.json` as well, and release that dependency first.
2. Add `## Release <x.y.z>` at the top of `CHANGELOG.md`, with `**Features**`, `**Bugfixes**` and `**Breaking changes**` subsections as needed, one bullet per user-visible change.
3. Run the checks, then commit the bump together with the change: `MHE-<n> <what changed>`.
4. Push the `MHE-<n>` branch and open a PR against `master`. The person you're working with squash-merges it.
5. Tag the squash-merge commit on `master` as `v<x.y.z>`, lightweight. A tag on a branch commit points at nothing once the branch is squashed. Pushing a tag is the person's step, so give them the command, after checking that `git log -1 origin/master` is the merge commit (otherwise tag its SHA):

   ```sh
   git fetch -q origin && git tag v<x.y.z> origin/master && git push origin v<x.y.z>
   ```

   If they said to commit straight to `master`, tag the local commit and give them `git push --atomic origin master v<x.y.z>`.

The module is released when `git ls-remote --tags origin v<x.y.z>` shows a commit whose `metadata.json` says `<x.y.z>` and whose `CHANGELOG.md` has the entry.

A major release is finished once every module that depends on this one allows the new major. List each dependent's range:

```sh
for m in ../puppet-*; do git -C "$m" fetch -q origin && git -C "$m" show origin/HEAD:metadata.json | grep -A1 '"mindhive/<name>"' | sed "s|^|${m#../}: |"; done
```

For each range that stops below the new major, check this release's breaking changes against what the dependent uses. Then raise the upper bound, move its spec fixture to the new tag, and release it as a patch through the steps above. A release that only widens a range changes nothing on hosts, so control repos keep their existing pin.

Hosts get the release once a control repo pins the tag: the Releasing section of the control repo's `AGENTS.md` covers it. The tag must be on GitHub first, or r10k and onceover fail to install the module. Find the current pins with:

```sh
for r in ../*-control; do git -C "$r" fetch -q origin && git -C "$r" grep -n -A1 "puppet-<name>.git" origin/production -- Puppetfile | sed "s|^|${r#../}: |"; done
```

## VoxBox gotchas

* VoxBox uses its own `/opt/voxbox/Gemfile` and `/opt/voxbox/Rakefile`, so modules have neither, and msync deletes any that `jig convert` writes.
  * Put lint config in `.puppet-lint.rc`, not in Rakefile tweaks.
  * A gem the image lacks can't be added from the repo.
* Lint is Vox Pupuli strict: extra plugins, and warnings fail the run. Run `lint_fix` first, then fix the rest by hand.
  * `lint_fix` can emit `else {[] }`, which fails a whitespace check however it is spaced. Rewrite it as a selector assigned to a variable outside the resource.
  * Move selectors and conditionals out of resource bodies into variables.
* facterdb has no legacy facts (`$::osfamily`, `ipaddress`, ...). Use structured facts such as `$facts['os']['family']`. If a fixture module you don't own reads a legacy fact, derive it in `spec/spec_helper_local.rb` with a comment saying why:
  `add_custom_fact :osfamily, ->(_os, facts) { facts[:os]['family'] }`
* In GitHub Actions, run the image with `docker run` from a host step. A `container:` job can't work, because the image is Alpine and JavaScript actions such as checkout fail in it.

## Spec customization

`spec/spec_helper.rb` is synced from msync, and `jig convert` overwrites it. Put spec customization in `spec/spec_helper_local.rb` and module facts in `spec/default_module_facts.yml`.

## Fixtures

Use https URLs for git fixtures in `.fixtures.yml`. CI has no SSH key. It clones private `mindhivenz` repos with a `cicd-mindhivenz` GitHub App token, so give the App access to a private repo before using it as a fixture. The App credentials are shared only with private repos, so a public module can't have private fixtures.

`fixtures:prep` installs the fixtures into `spec/fixtures/modules/`, which is gitignored, so an IDE can navigate into them. Never edit a fixture there. The git hooks keep it current, but after editing `.fixtures.yml` by hand, reinstall them with `scripts/voxbox.sh fixtures:prep`.

## Git hooks

The hooks in `.githooks/` reinstall `spec/fixtures/modules/` when a branch switch, pull or rebase changes `.fixtures.yml`. If Docker isn't running, they warn and leave the fixtures stale. Setup turns them on.

## Downtime

Each site has a daily downtime, usually 2 hours in the early morning local time. Changes that could disrupt a host in service, such as upgrades, restarts and reboots, are applied only during it. Before adding or changing anything that could disrupt a host, read [docs/agents/downtime.md](docs/agents/downtime.md).

## Issue tracker

Issues are tracked in Jira (project MHE) via the Atlassian MCP. Before creating, reading or closing a ticket, read [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md). Triage labels are applied as Jira labels: see [docs/agents/triage-labels.md](docs/agents/triage-labels.md).

## Adding components

`scripts/voxbox.sh jig new class|defined_type|function|fact|task <name>` adds a component and its spec in the module layout.

## Building

* `scripts/voxbox.sh jig build` writes the package to `pkg/`. It needs `summary` and `source` in `metadata.json`.
* The `[build]` section of `jig.toml` controls what is packaged. It ignores `.gitignore`.
  * `deny` mode packages only the allowlisted directories (`manifests/`, `files/`, ...) plus exceptions. It can't exclude a path inside an allowlisted directory, such as a local `files/**/.venv`.
  * In that case use `allow` mode, with exceptions listing the dev files.
* Check the package with `tar -tzf pkg/<file>.tar.gz`.
