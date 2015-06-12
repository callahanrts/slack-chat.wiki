# Default Keybindings
The default Slack Chat Keybindings work by entering a slack-chat mode. Press `ctrl-s` to toggle the slack chat mode. While in the slack-chat mode, you can press `j` and `k` to move the conversation selection up or down, as well as `l` and `h` to open and close the selected conversation.

```cson
'atom-workspace':
  'cmd-m': 'slack-chat:toggle'
  'ctrl-j': 'slack-chat:move-down'
  'ctrl-k': 'slack-chat:move-up'
  'ctrl-l': 'slack-chat:open-conversation'
  'ctrl-o': 'slack-chat:close-conversation'
```

# Customization

You can rebind the up/down/open/close commands to new keybindings.
```cson
'atom-workspace':
  'j': null
  '{new key}': 'slack-chat:move-down'
  ...
```