If the hot keys get corrupted and you need to reset the hotkey data then do the following.

* Find the folder AudioSwitcher.exe is located.
* Open AudioSwitcher.json in a text editor
 * You will need to have [Hide protected operating system files](http://windows.microsoft.com/en-ca/windows7/change-folder-options) unchecked for the file to be unhidden.
* Clear out the data for hotkeys
 * The line should look like this when finished `"HotKeys" : "",`
* Save changes to AudioSwitcher.json and restart AudioSwitcher.exe
