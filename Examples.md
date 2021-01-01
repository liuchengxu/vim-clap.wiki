_The examples here are community-driven and not guaranteed to be bug-free._

_Ensure your code is tested at least by yourself before adding it here._

## Table of Contents

- [Open dotfiles](#open-dotfiles)
- [Execute custom commands](#execute-custom-commands)

### Open dotfiles

```vim
let g:clap_provider_dotfiles = {
      \ 'source': ['~/.vimrc', '~/.spacevim', '~/.bashrc', '~/.tmux.conf'],
      \ 'sink': 'e',
      \ 'description': 'Open some dotfile',
      \ }
```

Use `:Clap dotfiles` to open some dotfiles quickly.

### Execute custom commands

```vim
let g:clap_provider_commands = {
      \ 'source': ['Clap debug', 'UltiSnipsEdit'],
      \ 'sink': { selected -> execute(selected, '')},
      \ 'description': 'Execute some command',
      \ }
```

Use `:Clap commands` to execute the custom commands.