# Default Keybindings
The default Slack Chat Keybindings work by entering a slack-chat mode. Press `ctrl-s` to toggle the slack chat mode. While in the slack-chat mode, you can press `j` and `k` to move the conversation selection up or down, as well as `l` and `h` to open and close the selected conversation.

```cson
'atom-workspace':
  'cmd-m': 'slack-chat:toggle'
  'ctrl-s': 'slack-chat:toggle-mode'

'.slack-chat':
  'j': 'slack-chat:move-down'
  'k': 'slack-chat:move-up'
  'l': 'slack-chat:open-conversation'
  'h': 'slack-chat:close-conversation'
```

# Customization
To change the slack-chat mode toggle key, put the following in your `keymap.cson`
```cson
'atom-workspace': 
  'ctrl-s': null
  '{new key}': 'slack-chat:toggle-mode'
```
In a similar fashion, you can rebind the up/down/open/close commands to new keybindings.
```cson
'.slack-chat':
  'j': null
  '{new key}': 'slack-chat:move-down'
  ...
```