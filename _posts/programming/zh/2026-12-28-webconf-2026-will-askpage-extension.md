---
layout: single
title: "Will 保哥的「頁問」：在 Chrome 裡直接問網頁，還能叫它動手"
date: 2026-12-28 09:00 +0800
category: programming
author: Marvin Lin
tags: [WebConf, AI, AI Agent, Chrome Extension, 研討會心得]
lang: zh
summary: "「頁問」是 Will 保哥做的 Chrome extension，可以直接問 AI 眼前這一頁在講什麼，也可以叫它填表、點按鈕、改版面。這篇整理它怎麼用、為什麼這樣設計，還有用代理模式之前要知道的事。"
description: "「頁問」是 Will 保哥做的 Chrome extension，可以直接問 AI 眼前這一頁在講什麼，也可以叫它填表、點按鈕、改版面。這篇整理它怎麼用、為什麼這樣設計，還有用代理模式之前要知道的事。"
---

*英文版：[AskPage (頁問) by Will 保哥: Ask Any Web Page Questions in Chrome, or Have It Do Things for You](/en/programming/webconf-2026-will-askpage-extension/)。*

「[頁問](https://chromewebstore.google.com/detail/lehmnfefdojedijepclonkbajnjonnji)」(AskPage) 是 Will 保哥做的 Chrome extension。打開一個網頁，按下 `Ctrl+Shift+Y`（Mac 是 `Command+Shift+Y`），就會跳出對話框，讓你直接問 AI 這一頁的內容。它也可以動手，幫你填表、點按鈕，或是把頁面改成暗黑模式。

保哥在 WebConf 講的就是這個 extension 是怎麼做出來的，題目是〈頁問背後的秘密：自製 harness 的心得分享〉。[保哥場次共筆](https://hackmd.io/@webconf/S1trYGikXx/%2F_J8emfOVRuuTcNn134IFjg)

## 先從問問題開始

頁問可以從 Chrome Web Store 安裝，[原始碼](https://github.com/doggy8088/ask-page-extension)也放在 GitHub 上，另外還支援 Edge 和 Safari。它沒有自己的 AI 後端，第一次使用要先選 AI 服務，填自己的 API key。Gemini、OpenAI、Anthropic 都可以接，也可以接自己電腦上的 Ollama。

設定好之後，最簡單的用法是詢問模式：

- 直接打字問，例如「用三句話解釋這段」。
- 先選取一段文字再打開對話框，AI 會專注在你選的內容。
- 輸入 `/summary`，總結整個頁面。
- 按「截圖」，把目前的畫面一起送出去，也可以先在上面圈出你要問的地方。

常用的提示詞還可以存成自己的技能，之後打 `/技能名稱` 就能執行。

## 切到代理模式，叫它動手

詢問模式只負責回答，要讓它操作頁面，就要切到代理模式。共筆裡記的例子有移除按鈕、把主題色改成暗黑模式，還有改圓角、換 logo。專案的說明裡也有比較日常的用法，像是「幫我將所有欄位寫入假資料」。

共筆裡有一段在講，頁問不是爬蟲，也不是 RPA。RPA 的步驟是事先寫好的，頁問則是讓模型看當下的頁面，自己決定下一步。網頁改版了，重新看一次就好。它就在你正在看的分頁裡動作，所以你已經登入的網站，它也能直接操作。

如果要讓它執行 JavaScript 來改頁面，新版 Chrome 還要到 extension 的詳細資料頁，打開 Allow User Scripts。

## 它怎麼看一個網頁

最直覺的做法，是把網頁的 HTML 整包交給模型。保哥拿了四個網頁來量，下面是投影片上的數字，單位是估算的 token：

| 網頁 | 過濾後 HTML | AX Tree（去 URL） | 主要內容純文字 |
| --- | ---: | ---: | ---: |
| 維基百科「JavaScript」 | 96,361 | 28,659 | 9,900 |
| GitHub microsoft/vscode | 67,668 | 5,767 | 1,971 |
| iThome 首頁 | 27,424 | 6,776 | 4,677 |
| MDN「Your first form」 | 7,073 | 10,574 | 2,764 |

維基百科那一頁，光是過濾後的 HTML 就超過九萬六千個 token。而且代理模式不是問一次就結束，投影片上寫，工具迴圈最多 50 輪，每一輪都要把這包 HTML 再送一次。

所以頁問的代理模式不送整包 HTML，改送一份精簡快照。快照的格式參考 AX Tree (Accessibility Tree)，也就是螢幕閱讀器「聽到」的網頁：排版用的 `div` 和 `span` 不見了，留下連結、按鈕和輸入框，再幫它們編號，頁問把這個編號叫做 ref。

```text
textbox "關鍵字" e11
button "送出" e12
```

模型要點按鈕，只要說「點 `e12`」，不用自己從 HTML 裡拼出 CSS selector。快照的大小也有上限，預設是 8,000 個 token。上面的表裡，MDN 那一頁的 AX Tree 反而比 HTML 大，專案文件的解釋是側欄那一長串導覽也算進去了。所以快照會先把導覽這類區塊收起來，模型需要時再用工具打開來看。

## 點了連結，頁面跳走了怎麼辦

頁問的 agent loop 跟著網頁一起載入，也跟著網頁一起消失。好處是它就在 DOM 旁邊，讀寫都很直接。代價是模型點了一個連結，頁面一跳轉，loop 就沒了。

所以每個工具執行之前，頁問會先把對話紀錄寫下來。到了同一個網站的下一頁，再打開對話框，之前的對話還在，沒做完的步驟會標成「已中止」，你可以接著往下問。保哥的心得是，把「中斷」當成正常路徑來設計。

## 用代理模式之前要知道的事

第一，你送出問題時，頁面內容也會一起送到你選的 AI 服務。它能看到你登入後的頁面，所以在信箱或公司後台打開它之前，要先想一下裡面的內容能不能送出去。

第二，它動手之前不會停下來問你。共筆裡記了一句：「提示詞不是信任邊界」，意思是在提示詞裡寫「不要送出表單」，不能當成保險，真的要擋，就要擋在工具執行的那一層。頁問已經把工具分好風險等級，讀頁面是唯讀，點擊和填表算有外部副作用，執行 JavaScript 是高衝擊。

它也準備了兩種模式：`observe` 只標註風險、不擋，`enforce` 沒核准就擋。不過照[專案文件](https://github.com/doggy8088/ask-page-extension/blob/main/docs/GOVERNED_TOOL_EXECUTION.md)的說明，目前還是用 `observe` 在跑，核准的畫面還沒接上。

## 模型以外的一切

保哥把這些模型以外的東西叫做 harness：給模型看多少、有哪些工具可以用、斷掉怎麼接、哪些事要擋。共筆裡有一條式子：Agent = Model + Harness。

頁問接的模型可以隨時換，換了之後，快照、ref 和對話紀錄都還是同一套。

共筆：[HackMD](https://hackmd.io/@webconf/S1trYGikXx/%2F_J8emfOVRuuTcNn134IFjg)
