# Portfolio
個人簡歷網站（Portfolio）
# 個人作品集網站 Portfolio

## 專案介紹
使用 HTML、CSS 與 JavaScript 製作個人作品集網站，展示個人簡介、技能、經歷及作品，並支援手機與電腦瀏覽

## 使用技術
- HTML5
- CSS3
- JavaScript
- Git / GitHub
- GitHub Pages

## 網站功能
- 個人簡介與聯絡資訊
- 技能進度展示
- 學習及工作經歷
- 個人作品展示
- 響應式網頁設計
- 網頁互動效果

## Git 版本控制紀錄
- 建立專案與首頁。
- 建立 `feature/skills-section` 分支修改技能區塊
- 使用 Pull Request 合併至 `main`

## A/B 測試紀錄

**A 版本**
- 分支：`test/design-a`
- 按鈕文字：「立即聯絡我」
- 建立 Pull Request 後關閉，未合併

**B 版本**
- 分支：`test/design-b`
- 按鈕文字：「歡迎與我聊聊」
- Pull Request 成功合併至 `main`

**最終選擇：B 版本**

B 版本語氣較親切自然，因此選擇 B 版本作為正式設計

## Git Revert 使用說明
這次作業中使用 `git revert` 回復了 `8e6eb49`（update skills section）這筆 commit，原因是修改技能展示區塊後，發現需要撤銷該次修改，因此使用 `git revert` 還原變更。
透過這次操作，我學會在保留 Git 提交歷史的情況下，安全地回復先前的修改