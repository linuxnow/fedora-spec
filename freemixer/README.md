# Build order

Dependencies traced from each spec's `BuildRequires`/subpackage `%files`.

## 0. External prerequisites (outside this directory)

- `clap/clap.spec` -> provides `clap-devel` (>= 1.2.10; Fedora carries 1.2.7),
  needed by `omx-clap-host.spec`

## 1. No local dependencies

- `libdiginet.spec`
- `libmackie.spec`
- `libreac.spec` (FreeREAC org)
- `omx-contract.spec`

## 2. Depend only on tier 1

- `libsurface.spec` (needs libdiginet + libmackie)
- `reac-pw.spec` (needs libreac)
- `omx-dsp.spec` (needs omx-contract)
- `plugin-hostd-protocol.spec` (needs omx-contract, omx-dsp)

## 3. plugin-db.spec

Needs plugin-hostd-protocol and omx-contract.

## 4. omx-clap-host.spec

Repo name is `omx-clap-core` (package name `omx-clap-host`). Needs tier 0's
`clap-devel`, plugin-db, plugin-hostd-protocol, omx-dsp and omx-contract. It
no longer needs plugin-hostd, so the two no longer depend on each other.

## 5. plugin-hostd.spec

Needs plugin-db, plugin-hostd-protocol and omx-contract; its `%check` (on by
default) also needs omx-clap-host-tests and omx-clap-core-contract from tier 4,
so it builds in one pass, tests included.

## 6. Depend on plugin-hostd + omx-contract

- `omx-panel.spec` (needs omx-contract-data, plugin-hostd-contract, omx-dsp)
- `plugin-qualify.spec` (needs plugin-db, plugin-hostd-protocol, omx-contract,
  omx-clap-lv2 from omx-clap-host, omxdsp from omx-dsp)

## 7. omx-plugins.spec

Needs omx-dsp, omx-contract, omx-clap-host, plugin-hostd, omx-panel, and
plugin-qualify - the most downstream package.

## 8. plugin-qualification-records.spec

The package formerly named `omx-qualification-records`, from
`Open-Mixer/plugin-db-qualification`; it obsoletes and provides the old
names. No local BuildRequires (noarch, data-only), but install it after
plugin-qualify.

## Notes on GitHub orgs

- The spec upstream repos are in `Open-Mixer` (the project is OpenMixer; the
  old `FreeMixer` org name still redirects) and `FreeREAC` for
  `libreac.spec`/`reac-pw.spec`.
- Every `Source0` is the tag's archive (`%{url}/archive/refs/tags/v%{version}.tar.gz`);
  `%autosetup -n` names the directory that archive unpacks to
  (`<repo>-<version>`), which differs from the package name for
  `omx-clap-host` and `plugin-qualification-records`.
