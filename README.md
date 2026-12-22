# Rowset Homebrew tap

Installs [Rowset Studio](https://rowset.dev), a local database workspace with
a browser GUI and the `rowsetsh` shell, on macOS (Apple silicon and Intel) and
Linux (x64 and ARM64).

```sh
brew install rowsetdev/tap/rowset
rowset open
```

Update with `brew upgrade rowset`; remove with `brew uninstall rowset`. Your
connections, notebooks and keys stay in your user data directory.

The formula installs the release binaries of
[rowsetdev/rowset-studio](https://github.com/rowsetdev/rowset-studio/releases),
checked against the release's SHA256SUMS. The release workflow there rewrites
`Formula/rowset.rb` for every new version; change
`scripts/homebrew-formula.sh` in that repository instead of the formula here.

Rowset is licensed under the PolyForm Noncommercial License 1.0.0.
