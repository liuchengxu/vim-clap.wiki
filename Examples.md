_The examples here are community-driven and not guaranteed to be bug-free._

_Ensure your code is tested at least by yourself before adding it here._

## Table of Contents

- [Open dotfiles](#open-dotfiles)

### Open dotfiles

```vim
let g:clap_provider_dotfiles = {
      \ 'source': ['~/.vimrc', '~/.spacevim', '~/.bashrc', '~/.tmux.conf'],
      \ 'sink': 'e',
      \ }
```
Use `:Clap dotfiles` to open some dotfiles quickly.