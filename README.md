# markdownlint-cli2 as a snap

Snap packaging for [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2),
a fast, flexible, configuration-based command-line interface for linting
Markdown and CommonMark files.

The snap bundles the Node.js runtime, so it works on any Linux distribution that
runs snapd and needs no system Node.js.

## Usage

```bash
snap install markdownlint-cli2 --edge   # once published; see "Publishing"
markdownlint-cli2 "**/*.md" "#node_modules"
```

Run `markdownlint-cli2 --help` for the full syntax. The tool behaves as it does
when installed from npm, with the confinement notes below.

## How it is packaged

| Choice | Why |
| --- | --- |
| `base: core24` | A current, supported base. It ships the glibc (2.39) and libstdc++ that the Node.js binary needs, plus the CA store. |
| `plugin: npm` with `npm-include-node: true` | Downloads an official Node.js release, verifies its SHA-256, and installs the package with npm. core24 has no Node.js of its own. |
| `npm-node-version: "22"` | The package requires Node.js `>=22`. Version 22 is the LTS line and the only recent line that still publishes 32-bit ARM (`armv7l`) builds, which the `armhf` platform needs. |
| A pinned npm tarball as `source` | See "Why the npm tarball". |
| A wrapper as the app command | See "Why a wrapper". |
| `stage` exclusions | Removes npm, npx, corepack, the C++ headers and the man pages. They are only needed at build time; the built snap is 137 MB uncompressed, 40 MB compressed. |
| `confinement: strict` with the `home` plug | The tool lints files in the user's projects, so it needs to read and (with `--fix`) write there. |
| `personal-files` plug reading `~/.config/markdownlint` | `home` cannot reach hidden paths, so this grants read access to one directory where a config file can live. It is not auto-connected; see "Confinement notes". |

### Why the npm tarball

The source is the tarball the npm registry publishes for the release, pinned with
`source-checksum`. A tagged GitHub release was the alternative, and the two
were compared directly before choosing:

- **The content is identical.** `npm pack` on the `v0.24.2` tag produces a
  tarball with the same SHA-1 as the registry's, and installing either yields
  the same 1464-file tree with the same 88 dependency versions. The published
  package is what the tag's `files` list selects, so nothing is lost by not
  cloning the repository.
- **The tarball can be verified.** `source-checksum` makes snapcraft check the
  download's SHA-256 against the value recorded here, which was itself checked
  against the registry's integrity value. The git source has no equivalent: it
  fetches a ref and checks it out, with no checksum or signature verification,
  so a tag that is moved or re-pointed would be followed silently.
- **The build downloads less.** The tarball is 31 KB; the repository is 24 MB of
  working tree, most of it the 713-file test suite, which the build never uses.

The trade-off is that the source is the registry rather than the project's own
repository. If the registry is unavailable, the build fails, and the project's
git history is not present during the build. Neither matters here: the package
has no build step that needs the repository, and upstream publishes to the
registry as the release channel for this tool.

### Why a wrapper

The package's `bin` entry starts with `#!/usr/bin/env node`. A strictly confined
app does not inherit the caller's `PATH`, and the base snap contains no `node`,
so that shebang cannot be relied on to find the bundled interpreter. The
`override-build` hook therefore writes a small `bin/markdownlint-cli2-wrapper`
that runs the bundled `node` directly:

```sh
#!/bin/sh
exec "${SNAP}/bin/node" "${SNAP}/lib/node_modules/markdownlint-cli2/markdownlint-cli2-bin.mjs" "$@"
```

## Confinement notes

The snap is strictly confined. Things that behave differently from an npm
install:

- **Hidden files and directories in your home are not readable.** The `home`
  plug grants access to non-hidden files only. A project in a dot-directory, or
  one whose path passes through one, cannot be linted in place. Lint a copy
  outside a hidden path, or install the tool from npm or Docker for that project.
- **A config file in `~/.config/markdownlint` is readable after one manual
  step.** The `personal-files` plug covers that directory, which `home` cannot
  reach because it is hidden. It is not auto-connected, so run
  `snap connect markdownlint-cli2:personal-files` once.
- **`~/bin` is read-only.** The `home` plug denies writes under `~/bin`, so
  `--fix` cannot save changes to files there.
- **`~` in globs is expanded by your shell**, not by the tool, so leave `~/...`
  unquoted. That expansion happens before the snap runs and yields the real path.
- **`$HOME` is not your real home directory.** Like every strict snap, the tool
  sees a per-snap data directory as `HOME`, and your real home is in
  `SNAP_REAL_HOME`. The tool resolves a leading `~` in `modulePaths` and
  `customRules` from `HOME`, so `~` there refers to the snap's data directory, not
  your real home. Environment variables are not expanded in these settings, so
  use an absolute path for anything in your real home.
- **Custom rules, formatters and plugins are not bundled.** They are loaded from
  the project being linted, so install them into that project with npm as usual.
  A rule referenced by bare name must be resolvable from the project directory.
- **Files outside your home need extra access.** Projects on removable media or
  system paths are not visible unless the relevant interfaces are connected.

## Building

```bash
snapcraft
```

The build needs network access to download Node.js from nodejs.org and the
package's dependencies from the npm registry.

## Updating to a new release

1. Set `version` to the new release number.
2. Change the release number in the `source` tarball URL to match.
3. Set `source-checksum` to the SHA-256 of the new tarball. Get it from
   `curl -L <source-url> | sha256sum`, and check it against the registry's
   integrity value for that version.
4. Build with `snapcraft` and try the snap.

`npm-node-version: "22"` follows the latest 22.x release, so Node.js security
updates are picked up by rebuilding without a packaging change.

## Publishing

The snap is not yet in the Snap Store. To publish it:

1. Register the name: `snapcraft register markdownlint-cli2`. The name was
   unregistered when this packaging was written, but check before relying on
   that.
2. Build and test the snap locally.
3. Upload it: `snapcraft upload --release=edge markdownlint-cli2_0.24.2_*.snap`.

Publishing under the project's own name suggests an official package, so it is
worth asking the upstream maintainer first, or using a name that makes the
third-party status clear.

## License

The packaging files in this repository are provided under the same MIT license
as markdownlint-cli2. The snap bundles Node.js, which is also MIT licensed, and
markdownlint-cli2's dependencies under their own licenses.
