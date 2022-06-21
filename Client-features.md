(W): Windows, (M): macOS, (L): Linux  

### Settings
- Disable Frame Rate Limit *
- Accelerated Canvas *
	- Only disable this if you have problems or performance issues with your GPU.
- ANGLE Graphics Backend * (W)
	- Using "D3D9" may help with window capture.
	- Performance of the client can be affected by this option.
	- If you are experiencing problems like crashes, try using a different backend.
- Color Profile *
- In-Process GPU *
	- Enabling this may help with window capture.
- Chromium Flags *
	- This setting could overwrite existing flags/settings such as `force-color-profile` (Color Profile setting).
- Discord Rich Presence *
- Auto Update Behavior
	- Setting this to "Download" is highly recommended since you won't have to worry about manually updating the client but other options are here in case you don't wish the automatic updates.
- Resource Swapper Mode *
- Resource Swapper Path
	- Defaults to `<documents>/idkr/swap`
- Enable Userscripts *
	- Only use truly trusted scripts, they are more dangerous than web extensions. It can cause serious damage if used wrongly.
	- [Example script](https://gist.github.com/Mixaz017/bb6d334c4718a4c4bb626380d3844bc8)
	- This is an experimental feature!
- Userscripts Path
	- Defaults to `<documents>/idkr/scripts`
___
*: setting applies after restarting  
\<documents>: Your OS's document folder (`%userprofile%/Documents` in default Windows).

### Keyboard Shortcuts
Most of "Control" key can be replaced by "Command" key in macOS.  
| Shortcut | Action |
| --- | --- |
| Control + Shift + Delete | Clear Cache and Restart |
| Escape | Exit Pointer Lock |
| F5 | Reload |
| Shift + F5 | Force Reload |
| F6 (Game window) | Navigate to Main Page (Seek Match) |
| F11 | Toggle Full Screen |
| Control + Shift + I (WL)<br>Command + Option + I (M)<br>F12 | Toggle Developer Tools |
| Alt + Left (WL)<br>Command + Left (M) | Go Back |
| Alt + Right (WL)<br>Command + Right (M) | Go Forward |
| Control + F1 | Reset Client Settings |
| Shift + F1 | Open Settings File in an Editor |
| Control + L | Copy Current URL |
| Control + N | Open a Game Window |
| Control + Shift + N | Duplicate Current Window |
| Control + Alt + R | Restart |