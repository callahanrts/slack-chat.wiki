### Default Keybindings
Slack Chat does not implement any default keybindings. It is up to you to decide which keys make sense to bind to each command.

### Commands

Toggle the visibility of the Slack Chat panel.<br>
`slack-chat:toggle` 

Move the selection of channels/ims up or down.<br>
`slack-chat:move-down` <br>
`slack-chat:move-up`

Toggle the display of a channel/im.<br>
`slack-chat:open-conversation`<br>
`slack-chat:close-conversation`

Upload a selection of text to slack.<br>
`slack-chat:upload-selection`


### Customization

You can bind a key to any of Slack Chat's commands in the following manner:
```cson
# ~/.atom/keymap.cson
'.css-selector':
  'key-binding': 'slack-chat:command'
```

For example:
```cson
# ~/.atom/keymap.cson
'body':
  'ctrl-m': 'slack-chat:toggle'
```

You can find examples and information about keymaps in atom's [default `keymap.cson`](https://github.com/atom/atom/blob/master/dot-atom/keymap.cson)