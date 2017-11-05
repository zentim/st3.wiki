1. Package Control 插件管理 (必備):  
(參考: https://packagecontrol.io/installation)

2. ConvertToUTF8:  
解決不能顯示中文的問題。  
可以編輯並保存目前編碼不被 Sublime Text 支持的文件，特別是中日韓用戶使用的 GB2312、GBK、BIG5、EUC-KR、EUC-JP、ANSI 等。

3. Emmet:  
前端必備。

4. HTML-CSS-JS Prettify:  
選取想要格式化的內容後按 ` Ctrl + Shift + H `，可以格式化 html、css、js 三種文件類型。
(注意: 依賴 node.js，所以需安裝 node.js。)

5. BracketHighlighter:  
可匹配 [] () {} “” ” ，高亮標記，便於查看起始和結束標記。

6. DocBlockr:  
生成優美注釋。  
(參考: https://packagecontrol.io/packages/DocBlockr)

7. AutoFileName:  
當你在 "可能需要輸入路徑" 的地方時，外掛會從當前檔案位置出發給你相對路徑的提示。

8. SyncedSideBar:  
As you switch tabs Sublime highlights only files in folders that are already expanded. This plugin makes that work for all files.

9. Sublime​Code​Intel:  
Provides the following features:
* Jump to Symbol Definition - Jump to the file and line of the definition of a symbol.
* Imports autocomplete - Shows autocomplete with the available modules/symbols in real time.
* Function Call tooltips - Displays information in the status bar about the working function.

Using for Windows:
* Jump to definition = Alt+Click
* Jump to definition = Control+Windows+Alt+Up
* Go back = Control+Windows+Alt+Left
* Manual Code Intelligence = Control+Shift+space

10. ColorPicker:  
(注意: convertToUTF8 與 ColorPicker 發生快捷鍵衝突，使得按下相同的ctrl+shift+c，ColorPicker沒有反應，convertoUTF8的預設值GBK的快捷鍵也是ctrl+shift+c。)  
(解決方法: 開啟 Sublime Text > Preferences > Browse Packages，找到 ConvertToUTF8 文件夾，這邊主要使用windows系統只修改了 Default (Windows).sublime-keymap 檔案內的 ctrl+shift+c 為 ctrl+shift+alt+c。)

11. GitGutter:  
方便觀察程式碼的修改。

Preferences->Settings - User 的設定檔需要加入:
 ```
 "git_binary": "C:\\Program Files\\Git\\bin\\git.exe"
 ````
如果是使用 Linux 的可以透過 which git 找到你的 git 安裝位置，加入 git_binary 後面則是填入你的 Git 版本控制的安裝位置，這樣就可以啟用 Git Gutter 了。

12. Project​Manager:  
按 ` Ctrl + Shift + P ` 輸入 ProjectManager 關鍵字來管理 project。