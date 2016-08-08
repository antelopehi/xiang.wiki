1. 首先複製專案。<br>
  `git clone https://github.com/DevDG/dg_case.git`

2. 命令列切到該專案切到新的分支。<br>
 `git checkout -b 口口-口口口`<br>
分支標題為英文為主。並以中間現連接.
 若是需要即時修正線上錯誤必須以'Hotfix-' 開頭
 checkout -b 等於 git branch 口口-口口口 加 git checkout 口口-口口口

3. 開始修改檔案。<br>
 `git add -u`(保含刪除檔案的異動)<br>
 `git add .`(不包含刪除檔案的異動)<br>
 `git add 口口口口.口口口`(記錄單檔)<br>

4. 小階段小階段commit。(可重複3-4多次。)<br>
 `git commit -m "動作＋內容(空白區隔)"`<br>
  動作有 <br>
  * Add 新增程式碼 
  * Remove 移除程式碼
  * Fix 修改內容。
  * Refactor 重構
  * Delete 刪除檔案

5. 修改好了推上 git push origin 口口-口口口<br>

1. 線上合併跟討論。

1. 結束後開新任務 本地端 命令列切到 master 拉下最新的檔案。<br>
 `git pull --all` <br> (若有衝突解衝突)
 or <br>
 `git rebase`（不理會衝突直接下載遠端的）

重複2到7 結束開發流程。



git status 
察看目前版本狀況。
modified:修改
