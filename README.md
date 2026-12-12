# donacord-kitty-keyboard
An extension for [donacord](https://github.com/sparklost/donacord) discord TUI client, that adds kitty keyboard protocol support.  
All keybinding codes will remain same, but this will enable terminal-reserved bindings like Ctrl+Z, Ctrl+S, Ctrl+Enter...  
If running in tmux, dont forget to set `allow-passthrough`.  
NOTE: donacord keybinding resolver with `donacord --keybinding` argument, will still use original parser because extensions are not loaded at this point.  
Other kitty extensions: [donacord-image-pfp](https://github.com/sparklost/donacord-image-pfp), [donacord-image-inline](https://github.com/sparklost/donacord-image-inline).  


## Installing
See [official extensions documentation](https://github.com/sparklost/donacord/blob/main/docs/extensions.md#installing-extensions) for installing instructions.
Available options:
- Git clone into `Extensions` directory located in donacord config directory.
- Run `donacord -i https://github.com/sparklost/donacord-kitty-keyboard`
- Or use donacord client-side command `install_extension sparklost/donacord-kitty-keyboard`


## Disclaimer
> [!WARNING]
> Using third-party client is against Discord's Terms of Service and may cause your account to be banned!  
> **Use donacord and/or this extension at your own risk!**  
> If this extension is modified, it may be used for harmful or unintended purposes.  
> **The developer is not responsible for any misuse or for actions taken by users.**  
