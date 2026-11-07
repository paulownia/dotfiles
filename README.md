# dotfiles

## setup

    mkdir .dotfiles
    cd .dotfiles
    git clone git://github.com/paulownia/dotfiles.git
    ./setup.sh

## brew

    brew bundle --global

## zsh completion

Put custom completion files (`_<command>`) in `~/.local/share/zsh/functions`.

For example, in the case of the python task runner `poe`,

```
poe _zsh_completion > `~/.local/share/zsh/functions/_poe`
```

`.zshrc` runs `compinit -C` while `~/.zcompdump` is less than 24 hours old, so new completion files are not loaded until the cache is rebuilt. Rebuild it after adding a file:

    rm ~/.zcompdump && exec zsh

### docker

if you install docker via brew, no need to do this step.

    docker completion zsh > ~/.local/share/zsh/functions/_docker

