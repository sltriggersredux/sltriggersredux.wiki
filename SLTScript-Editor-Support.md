## Notepad++
There is a Notepad++ UDL language definition file available for import:
[notepad++.zip](https://github.com/user-attachments/files/21217991/notepad%2B%2B.zip)


Unzip the file somewhere you can find it later, run Notepad++, go to the menu and select "Language -> User Defined Language -> Define Your Language". Choose "Import...", select the file you unzipped, and complete the import. You should now see SLTScript as an available language and when you open a .sltscript file in Notepad++ it should be properly highlighted.

## Visual Studio Code (VSCode)
There is a VSCode workspace extension you can add to your workspace (or install it globally) available:
[vscode-sltscript-support.zip](https://github.com/user-attachments/files/21217988/vscode-sltscript-support.zip)


Unzip the file to a folder location where you can find it. Either copy the contents into your VSCode workspace or leave it somewhere external. Once in your VSCode workspace, use Ctrl-Shift-P, select "Developer: Install Extension from Location..." and select not the folder you unzipped to, but actually enter the .vscode-extension/ subfolder where the package.json is located. VSCode should find the extension and install it. Opening .sltscript files in VSCode should now show syntax highlighting properly.