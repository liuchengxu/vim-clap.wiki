## Tips

### Intergrate with Quickfix List
To load search results into Vim's built-in quickfix list, press Tab to toggle
selection, once done, press Enter.  
Then, the selected entries should be populated into the quickfix list.

This method should work with any Clap search commands.
For example `:Clap git_files` , `:Clap grep` etc.

Note: toggling selection for all filtered results is currently not supported
yet.