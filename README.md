# getmirador/tap

Homebrew casks for [Mirador](https://github.com/getmirador/mirador), on macOS (Apple Silicon) and Linux (x64, arm64):

```bash
brew install --cask getmirador/tap/mirador
```

If you installed earlier from `sodre90/tap`, `brew update` keeps working through GitHub's redirect. To switch your local tap name:

```bash
brew tap getmirador/tap && brew untap --force sodre90/tap
```

The app updates itself, so `brew upgrade` leaves it alone. On Linux, install the libraries it needs first; Homebrew prints the `apt` and `dnf` commands.

`Casks/mirador.rb` is generated with `make cask` in the Mirador repository, for each release.
