If the hot keys get corrupted (for example if you reinstalled your sound devices) and you need to reset the hotkey data then do the following.

* Find the folder `AudioSwitcher.exe` is located.
* Open `AudioSwitcher.json` in a text editor
 * You will need to have [Hide protected operating system files](http://windows.microsoft.com/en-ca/windows7/change-folder-options) unchecked for the file to be unhidden.
* Clear out the data for hotkeys
 * The line should look like this when finished `"HotKeys" : "",`
* Save changes to `AudioSwitcher.json` and restart `AudioSwitcher.exe`

<br>Updates:
* The configuration file is now located at `<user profile>\AppData\Local\AudioSwitcher\AudioSwitcher.json` ([#1308](https://github.com/xenolightning/AudioSwitcher_v1/issues/1308), [9b8b0eba](https://github.com/xenolightning/AudioSwitcher_v1/commit/9b8b0eba9b2f8e5fd332c4233858e67f095bf746)).
* A "Clean All" button has been added to the "Hotkeys" tab, you can simply use it rather than manually editing the configuration file ([#829](https://github.com/xenolightning/AudioSwitcher_v1/issues/829), [c0190d91](https://github.com/xenolightning/AudioSwitcher_v1/commit/c0190d91131568853b80e62d905ff8b5b47426ab)).