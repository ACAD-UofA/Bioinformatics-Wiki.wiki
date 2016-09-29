# Atom

https://atom.io/

## Atom/Install Shell Commands
> for setting 'atom' and 'apm' in path

## Packages
# Script (run code within Atom)
# autocomplete-plus
# autocomplete-paths

apm install script autocomplete-paths git-plus merge-conflicts sublime-style-column-selection

apm uninstall autocomplete-plus # Now bundled with Atom

## git-plus
Cmd-Shift-H -> Showing the Git-Plus Palette
Cmd-Shift-A S -> Show current status (git status)
Cmd-Shift-A P -> Add all commit and push
Cmd-Shift-A a -> Git Add All and Commit


## Add keyboard shortcuts in keymap.cson – cmd+shift+P -> Application: Open your keymap)
'body':
  # loop through panes
  'ctrl-`': 'window:focus-next-pane'
  'ctrl-shift-`': 'window:focus-previous-pane'
  # scroll by page "TextWrangler-like"
  'alt-up': 'core:page-up'
  'alt-down': 'core:page-down'

## Also
http://brendankemp.com/essays/atom-is-ready-to-be-your-editor/
