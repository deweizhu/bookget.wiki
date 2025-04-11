部分網站可能需要真人識別、用戶鑑權，才可以下載。例：familysearch.org   
****
自 bookget v24.0111 開始，For Windows 版 bookget-gui.exe 程序，其功能主要用於寫【cookie.txt】

### 用戶鑑權
此方法适用于其它需要「用户登录」的网站。
1. 下載「韓國國家圖書、香港中文大學」時會自動彈出 bookget-gui 瀏覽器。
2. 下載其它需要登錄的網站時，以例：familysearch 爲例。
3. 請手動打開 bookget-gui 瀏覽器，訪問網址 https://www.familysearch.org/search/collection/1787988 
4. 輸入用戶名、密碼登錄成功後，點左上角「刷新」圖標按鈕，此時會生成 cookie.txt 文件。 
5. 打開 bookget 粘貼要下載的URL，回車即可開始。 例如：
```
https://www.familysearch.org/ark:/61903/3:1:3QS7-L9S9-WS92?view=explore&groupId=M94X-6HR
```

圖文教程參考：[香港中文大學圖書館](https://dev.azure.com/zhudw/bookget/_wiki/wikis/bookget_wiki/22/08-%E9%A6%99%E6%B8%AF%E4%B8%AD%E6%96%87%E5%A4%A7%E5%AD%A6%E5%9B%BE%E4%B9%A6%E9%A6%86)