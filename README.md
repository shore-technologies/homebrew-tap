# Shore Technologies Homebrew tap

Formulae for the tools of [Shore Technologies](https://github.com/shore-technologies).

```sh
brew install shore-technologies/tap/teesta
```

| Formula | Project |
| --- | --- |
| `teesta` | [TEESTA](https://teesta.io): build and verify images for trusted execution environments |

`Formula/teesta.rb` is written by the publishing workflow of the
[TEESTA repository](https://github.com/shore-technologies/teesta) each time it
publishes a new latest release; it installs the release binary for your
machine and checks its SHA-256 digest. The formula appears here with the first
release. Do not edit it by hand: a change belongs in `packaging/formula.sh` of
that repository.
