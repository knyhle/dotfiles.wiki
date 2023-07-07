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
```

Update Submodules
```bash
git submodule update --remote
```