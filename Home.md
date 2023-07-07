# dotfiles

Reference Links:
- [Git](https://drewdevault.com/2019/12/30/dotfiles.html)

Install
```bash
cd ~
git init
git remote add origin git@knyhle.github.com:knyhle/dotfiles.git
git fetch
git checkout -f main
git submodule update --init --recursive

# update tmux plugins with tpm
~/.tmux/plugins/tpm/bin/install_plugins
```

Update Submodules
```bash
git submodule update --remote
```