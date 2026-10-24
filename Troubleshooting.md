## Picking an item does nothing, the text is only on the clipboard

Kurenai doesn't have Accessibility permission. Open System Settings > Privacy & Security > Accessibility and switch Kurenai on. If it's already on, switch it off and on again. This can happen after replacing the app with a new version.

## A shortcut doesn't react at all

Probably Secure Input. While a password field is focused, macOS blocks shortcuts for every app. Some password managers leave it on by mistake. Kurenai shows a warning in its menu when this happens. Switching to another app or restarting the password manager usually fixes it.

## ⇧⌘C sometimes copies nothing

Release the keys normally and wait a moment, Kurenai waits until Shift and C are up before copying. If an app still ignores it, please open an issue and say which app.

## I can't find the menu bar icon

On a MacBook with a notch, extra icons can hide behind it. Shortcuts still work. Open Kurenai again from Spotlight or Applications and the settings window appears.

## macOS says the app is damaged

Download the zip again, unzip it with Finder (not a third party tool) and try once more.

Still stuck? [Open an issue](https://github.com/Lorder19/kurenai/issues/new/choose).

## Remote desktop (Windows App, Parallels Client, Citrix, Horizon)

Kurenai knows these apps forward keys to a Windows machine. When one of them is in front, Kurenai pastes with Ctrl+V instead of Cmd+V and waits a moment so the clipboard can reach the remote side first. Shift+Cmd+C sends Ctrl+C there and waits longer for the copied text to come back.

Clipboard sharing has to be on in the connection settings (in Windows App: edit the PC > Devices & Audio > Clipboard). If pasting still brings the old text, the connection is slow to sync: paste again after a second.
