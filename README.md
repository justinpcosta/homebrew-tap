# homebrew-tap

Homebrew tap for [Bindarr](https://github.com/justinpcosta/bindarr).

## Usage

```sh
brew tap justinpcosta/tap
brew install bindarr
brew services start bindarr        # daemon under launchd / Linux systemd
```

## How this stays in sync

`Formula/bindarr.rb` is **auto-pushed** to this repo by the
[Bindarr release pipeline](https://github.com/justinpcosta/bindarr/blob/main/.github/workflows/release.yml).
Every `v*.*.*` tag on the source repo:

1. Builds + uploads the Python sdist as a Release asset.
2. Computes its SHA256.
3. Rewrites `url:` and `sha256:` in the canonical Formula source at
   [`packaging/homebrew/bindarr.rb`](https://github.com/justinpcosta/bindarr/blob/main/packaging/homebrew/bindarr.rb).
4. Pushes the updated file here as `Formula/bindarr.rb` (gated on the
   `HOMEBREW_TAP_TOKEN` secret being set on the source repo).

So this repo's only mutation pattern is bot-driven version bumps. Don't
hand-edit `Formula/bindarr.rb` — your edits will be overwritten on the
next release. File issues against the source repo instead.

## Bootstrapping (first-time setup)

This directory at `packaging/homebrew-tap/` in the source repo is the
template for this tap. To bootstrap:

1. Create an empty repo named exactly `homebrew-tap` under your GitHub
   account (the user/org is what `brew tap` looks up).
2. Copy this README and a placeholder `Formula/bindarr.rb` into it
   (the next release will overwrite the placeholder).
3. Generate a fine-grained personal access token scoped to that one
   repo with `Contents: read/write` permission.
4. In the source `bindarr` repo, add the token as a secret named
   `HOMEBREW_TAP_TOKEN`.
5. Tag the next release; `tap_sync` will push the Formula
   automatically.

If `HOMEBREW_TAP_TOKEN` is unset, the release pipeline skips this step
gracefully — the Formula is still attached to each Release as an
artifact, so manual taps remain a path.
