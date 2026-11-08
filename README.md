# homebrew-tap

Homebrew formulae for [junior](https://github.com/junior)'s tools.

```bash
brew install junior/tap/skilla
brew install junior/tap/s3tx
brew install junior/tap/kcx
```

| Formula | What it is |
|---------|------------|
| [`skilla`](https://github.com/junior/skilla) | Install [agent skills](https://agentskills.io/) from git repos, plain bash, no Node |
| [`s3tx`](https://github.com/junior/s3tx) | Move files in and out of locked-down machines through a private S3 bucket and short-lived presigned URLs; the far end needs only curl |
| [`kcx`](https://github.com/junior/kcx) | One kubeconfig file per cluster: a context and namespace switcher, cluster profiles that fetch a kubeconfig by short name through your platform's command with a brokered secret, and a read-only shell for AI tools; built from source, and its release workflow keeps this formula current |

## Tap trust

Since Homebrew 6, a formula from a tap is loaded only once you trust it. The
one-line install above needs nothing extra: a fully qualified name trusts that
formula by itself.

Installing by short name needs one more command:

```bash
brew tap junior/tap
brew trust junior/tap          # or: brew trust --formula junior/tap/skilla
brew install skilla
```

In a Brewfile, mark the entry trusted, and `brew bundle` trusts the formula
before it installs it
([Homebrew Bundle](https://docs.brew.sh/Brew-Bundle-and-Brewfile#trusted)):

```ruby
brew "junior/tap/skilla", trusted: true
```

Without the trust, Homebrew says "Refusing to load formula junior/tap/skilla
from untrusted tap junior/tap", which reads like a broken formula but is not.
