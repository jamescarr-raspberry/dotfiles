# dotfiles

macOS (Apple Silicon) setup: zsh + oh-my-zsh, a global [mise](https://mise.jdx.dev) toolchain, GitHub CLI, and a Brewfile.

| File | Goes to | Purpose |
| --- | --- | --- |
| `.zshrc` | `~/.zshrc` | oh-my-zsh, mise activation, direnv hook, fzf keybindings, zoxide, atuin, Starship, eza aliases, zsh plugins |
| `.gitconfig` | `~/.gitconfig` | identity, `gh` credential helper, GPG signing, tuned defaults, aliases |
| `.config/mise/config.toml` | `~/.config/mise/config.toml` | global tools: node, python, uv, pnpm, opentofu, gh, bun, go, LSPs, linters |
| `.zprofile` | `~/.zprofile` | Homebrew shellenv (Homebrew first in PATH), OrbStack shell integration |
| `.config/git/ignore` | `~/.config/git/ignore` | global gitignore (macOS/editor junk, .direnv) |
| `.gnupg/gpg-agent.conf` | `~/.gnupg/gpg-agent.conf` | pinentry-mac, passphrase from login keychain, session-long cache |
| `Brewfile` | (used in place) | fonts, apps, OrbStack, zsh plugins, btop, eza, watchexec, git, git-extras, gnupg, pinentry-mac |
| `lefthook.yml` | (used in place) | gitleaks pre-commit hook for this repo |
| `mindspace/` | (used in place) | Mindspace advisor templates and worker recipes |

Files are plain copies, not symlinks.

## New machine

1. Install Homebrew: <https://brew.sh>, then `brew bundle --file=Brewfile` (includes OrbStack and the zsh plugins). Open OrbStack once to finish its setup.
2. Install oh-my-zsh: <https://ohmyz.sh> (`.zshrc` sources it).
3. Install mise to `~/.local/bin` (`.zshrc` hardcodes `/Users/james/.local/bin/mise`, so edit that path if the username differs):
   ```sh
   curl https://mise.run | sh
   ```
4. Copy the files into place:
   ```sh
   mkdir -p ~/.config/mise
   mkdir -p ~/.config/git && mkdir -m 700 -p ~/.gnupg
   cp .zshrc .gitconfig .zprofile ~/
   cp .config/mise/config.toml ~/.config/mise/
   cp .config/git/ignore ~/.config/git/
   cp .gnupg/gpg-agent.conf ~/.gnupg/
   ```
5. Install every tool in the mise config, then open a new shell:
   ```sh
   export PATH="$HOME/.local/bin:$PATH"
   mise install
   ```
6. Generate mise completions and fetch the tldr cache:
   ```sh
   mkdir -p ~/.oh-my-zsh/custom/completions && mise completion zsh > ~/.oh-my-zsh/custom/completions/_mise
   tldr --update
   ```
7. Log in to GitHub (browser) and install the `gh` extensions:
   ```sh
   gh auth login -p https -w
   gh extension install dlvhdr/gh-dash
   gh extension install seachicken/gh-poi
   gh extension install yusukebe/gh-markdown-preview
   ```
8. GPG signing key: generate one, then put its fingerprint in `~/.gitconfig` as `user.signingKey` (the committed value is the original machine's key), and upload it to GitHub:
   ```sh
   gpg --quick-generate-key "James Carr <james@raspberry.ai>" ed25519 sign 2y
   gpg --list-secret-keys --keyid-format=long
   gh auth refresh -h github.com -s write:gpg_key,read:gpg_key
   gpg --armor --export <FINGERPRINT> | gh gpg-key add --title "$(scutil --get ComputerName) $(date +%Y)"
   ```
   On the first signature, tick "Save in Keychain" in the pinentry dialog; after that, the login keychain supplies the passphrase and you won't be prompted again.

## Notes

- `.gitconfig` points the credential helper at the mise shim (`~/.local/share/mise/shims/gh`), so it survives `gh` upgrades.
- Tools track `latest` (node `lts`, python `3.13`); `mise up` upgrades them.
- No secrets live here; the `gh` token is in the macOS keyring.
- After cloning, run `lefthook install` inside this repo to enable the gitleaks pre-commit hook.
