1. 首先複製專案。
  `git clone https://github.com/DevDG/dg_case.git`

2. 命令列切到該專案切到新的分支。
 `git checkout -b 口口-口口口`
 checkout -b =>git branch 口口-口口口 加 git checkout 口口-口口口

3. 開始修改檔案。
 `git add -u`(保含刪除檔案的異動)
 `git add .`(不包含刪除檔案的異動)
 `git add 口口口口.口口口`(記錄單檔)

4. 小階段小階段commit。(可重複3-4多次。)
 `git commit -m "主題"`
  主題有 
* add- 
* edit-
* del-
5. 修改好了推上 git push origin 口口-口口口