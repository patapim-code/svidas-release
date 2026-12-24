# How releases are made

For the maintainers of Svidas. This repository holds no source code: only the release and checks
workflows, the security policy, the product page (`README.md`) and the releases.
The workflow checks out the private source with a read-only key, builds it on GitHub's
runners, and publishes each file with:

- `SHA256SUMS`: a checksum of every file;
- SBOMs in CycloneDX format: every component inside the programs, the desktop app and the
  npm package;
- `THIRD_PARTY_NOTICES.html` (and `-desktop.html`): the licence texts open-source components
  require;
- build provenance (SLSA Build Level 2): a signed record, made by GitHub, of which workflow
  built each file from which source commit. Anyone can check it with
  `gh attestation verify <file> --repo patapim-code/svidas-release`.

## Setting it up (once)

1. Create the public repository `patapim-code/svidas-release`. Copy into it:
   `workflows/release.yml` → `.github/workflows/release.yml`, plus `SECURITY.md`,
   `about.toml`, `about.hbs`, `README.md`, this file and the `images` folder at its root.
2. Make a key pair for reading the source, on your own computer:
   `ssh-keygen -t ed25519 -N "" -C svidas-release -f svidas-release-key`.
3. In the private repository `patapim-code/Johnny`: Settings → Deploy keys → Add deploy key.
   Paste `svidas-release-key.pub`. Leave **Allow write access** unticked.
4. In `svidas-release`: Settings → Secrets and variables → Actions → New repository secret,
   name `SOURCE_DEPLOY_KEY`, value: the contents of `svidas-release-key` (the private half).
   Then delete both key files from your computer.
5. In `svidas-release`: Settings → Code security → turn on **Private vulnerability
   reporting**.
6. Optional, for the npm package: an npm access token (granular, publish rights for the
   `svidas` package only) as the secret `NPM_TOKEN`.

## Making a release

1. In the private repository, set the version (workspace `Cargo.toml`, `desktop/Cargo.toml`,
   `desktop/tauri.conf.json`, `npm/svidas/package.json`), then tag and push: `git tag v0.2.0`
   and `git push origin v0.2.0`.
2. In `svidas-release`: Actions → release → Run workflow, enter the tag. Tick
   **publish_npm** to also publish the npm package.

The workflow runs only when started by hand, never on pull requests, and it never prints the
source. Its actions are pinned to exact commits.

## Running the checks

Actions is free for public repositories, so the source's checks run here too: Actions →
checks → Run workflow, and enter a branch, tag or commit of the private source (`main` by
default). It runs formatting, lint, every test on Linux, Windows and macOS, the benchmark
gates, the Worker and npm tests, the many-sites test and the supply-chain check. Its logs are
public, so each step prints only summary lines; run a failing command locally to see why.
