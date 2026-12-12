# dotfiles

macOS (Apple Silicon) setup: zsh + oh-my-zsh, a global [mise](https://mise.jdx.dev) toolchain, GitHub CLI, and a Brewfile.

| File | Goes to | Purpose |
| --- | --- | --- |
| `.zshrc` | `~/.zshrc` | oh-my-zsh, mise activation, direnv hook, fzf keybindings |
| `.gitconfig` | `~/.gitconfig` | identity, `gh` as HTTPS credential helper |
| `.config/mise/config.toml` | `~/.config/mise/config.toml` | global tools: node, python, uv, pnpm, opentofu, gh, bun, go, LSPs, linters |
| `Brewfile` | (used in place) | fonts and apps |

Files are plain copies, not symlinks.

## New machine

1. Install Homebrew: <https://brew.sh>, then `brew bundle --file=Brewfile`.
2. Install oh-my-zsh: <https://ohmyz.sh> (`.zshrc` sources it).
3. Install mise to `~/.local/bin` (`.zshrc` hardcodes `/Users/james/.local/bin/mise`, so edit that path if the username differs):
   ```sh
   curl https://mise.run | sh
   ```
4. Copy the files into place:
   ```sh
   mkdir -p ~/.config/mise
   cp .zshrc .gitconfig ~/
   cp .config/mise/config.toml ~/.config/mise/
   ```
5. Install every tool in the mise config, then open a new shell:
   ```sh
   export PATH="$HOME/.local/bin:$PATH"
   mise install
   ```
6. Log in to GitHub (browser) and install the `gh` extensions:
   ```sh
   gh auth login -p https -w
   gh extension install dlvhdr/gh-dash
   gh extension install seachicken/gh-poi
   gh extension install yusukebe/gh-markdown-preview
   ```

## Notes

- `.gitconfig` points the credential helper at the mise shim (`~/.local/share/mise/shims/gh`), so it survives `gh` upgrades.
- Tools track `latest` (node `lts`, python `3.13`); `mise up` upgrades them.
- No secrets live here; the `gh` token is in the macOS keyring.
