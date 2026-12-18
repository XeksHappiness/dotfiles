# Information

My dotfiles which I use for my pc and android phones with termux

Uses zsh with tmux and micro as editor

Installed using gnu stow(for now)

# Installation

NOTE: I recommend to don't use termux/ from my dotfiles because stow refuses to stow files for termux so they might need to be manually linked
```sh
stow --verbose=2 --adopt --dir=$HOME/.dotfiles/ --target=$HOME --restow stow/ asciinema/ bat/ gh/ git/ htop/ lazygit/ micro/ pip/ scripts/ tmux/ wget/ zsh/
```
