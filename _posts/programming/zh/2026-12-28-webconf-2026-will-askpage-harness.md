---
layout: single
title: "Will 保哥：讓 AI 讀一個網頁，該給它看多少？"
date: 2026-12-28 09:00 +0800
category: programming
author: Marvin Lin
tags: [WebConf, AI, AI Agent, Harness, 研討會心得]
lang: zh
summary: "Will 保哥在 WebConf 分享自製瀏覽器擴充功能「頁問」的 harness。把整包 HTML 丟給模型太貴，所以頁問先給一份精簡快照，模型需要細節時再自己去拿。"
description: "Will 保哥在 WebConf 分享自製瀏覽器擴充功能「頁問」的 harness。把整包 HTML 丟給模型太貴，所以頁問先給一份精簡快照，模型需要細節時再自己去拿。"
---

Will 保哥在 WebConf 分享了自己做的瀏覽器擴充功能「[頁問](https://github.com/doggy8088/ask-page-extension)」(AskPage)。在網頁上按 `Ctrl+Shift+Y`，就能直接問 AI 這一頁在講什麼。切到代理模式，還可以叫它填表、點按鈕，或是把頁面改成暗黑模式。

這場的題目是〈頁問背後的秘密：自製 harness 的心得分享〉。harness 指的是模型以外的一切：模型看得到什麼、能用哪些工具、做到一半斷掉怎麼辦，都歸它管。這篇只寫其中一條線：AI 要讀一個網頁，harness 該給它看多少？[保哥場次共筆](https://hackmd.io/@webconf/S1trYGikXx/%2F_J8emfOVRuuTcNn134IFjg)

## 把 HTML 整包丟進去？

最直覺的做法，是把網頁的 HTML 整包交給模型。保哥拿了四個網頁來量，下面是投影片上的數字，單位是估算的 token：

| 網頁 | 過濾後 HTML | AX Tree（去 URL） | 主要內容純文字 |
| --- | ---: | ---: | ---: |
| 維基百科「JavaScript」 | 96,361 | 28,659 | 9,900 |
| GitHub microsoft/vscode | 67,668 | 5,767 | 1,971 |
| iThome 首頁 | 27,424 | 6,776 | 4,677 |
| MDN「Your first form」 | 7,073 | 10,574 | 2,764 |

純文字最省，但看不出哪裡是按鈕、哪裡是輸入框。HTML 什麼都有，代價是維基百科那一頁，光是過濾後的 HTML 就超過九萬六千個 token。而且 agent 每用一次工具，就要再跟模型來回一輪。投影片上寫，工具迴圈最多 50 輪，每一輪都要把這包 HTML 再送一次。

AX Tree 是 Accessibility Tree，也就是螢幕閱讀器「聽到」的網頁。排版用的 `div` 和 `span` 不見了，留下來的是「這裡有一個搜尋框，叫做關鍵字」、「這裡有一顆按鈕，叫做送出」。保哥說，這也正好是 LLM 需要的視角。

不過 AX Tree 也不是每次都比較省，MDN 那一頁就比過濾後的 HTML 還大。專案文件裡的解釋是，側欄那一長串導覽也被算進去了。所以換成 AX Tree 還不夠，還要決定哪些先收起來。

## 先給摘要，要細節再來拿

頁問的做法，投影片上叫「漸進式揭露」(Progressive Disclosure)，從便宜到貴分成四層：

1. **精簡快照**：每次提問都會帶，大小控制在預算內。
2. **按需讀取**：模型覺得不夠，再用 `find`、`read_page`、`get_page_text` 去看細節。
3. **用 ref 動手**：點擊、輸入、選選項、填表。
4. **最後手段**：用 `run_js` 直接執行 JavaScript，最貴，也最危險。

ref 是快照裡每個可以操作的元素的編號，看起來像這樣：

```text
textbox "關鍵字" e11
button "送出" e12
```

有了編號，模型只要說「點 `e12`」，不用自己從 HTML 裡拼出 CSS selector。點完之後，頁問也只回傳受影響的那一塊，不會把整頁再送一次。

有些舊工具也因此用不到了。投影片上列了四個已經移除的工具，`get_page_title` 和 `click_element` 都在裡面。保哥在那一頁寫的心得是：「工具也會被淘汰：有了 ref，很多『方便的小工具』就不需要了。」

## 你的 runtime 隨時會被頁面殺掉

頁問的 agent loop 放在 content script 裡，跟著網頁一起載入，也跟著網頁一起消失。好處是它就在 DOM 旁邊，讀寫都很直接。代價是模型點了一個連結，頁面一跳轉，loop 就沒了。

所以每個工具執行之前，頁問會先把對話紀錄寫下來。頁面重新載入後，沒做完的步驟會標成「已中止」。保哥的心得是，把「中斷」當成正常路徑來設計。

## 提示詞不是信任邊界

AI 能點按鈕、能執行 JavaScript，接下來就要決定哪些事不能讓它直接做。共筆裡記了一句：「提示詞不是信任邊界」。你可以在提示詞裡寫「不要送出表單」，但模型不一定每次都照做。真的要擋，就要擋在工具執行的那一層。

頁問把工具分成不同的風險等級：讀頁面是唯讀，點擊和填表算有外部副作用，`run_js` 是高衝擊。治理層有兩種模式，`observe` 只分類、標註、稽核，不擋行為；`enforce` 是沒核准就擋，連治理模組不在也擋。

不過照[專案文件](https://github.com/doggy8088/ask-page-extension/blob/main/docs/GOVERNED_TOOL_EXECUTION.md)的說明，目前的介面還是用 `observe` 在跑，核准的 UI 還沒接上。所以現在用代理模式，它要點按鈕或執行 JavaScript 之前，還不會先停下來問你。

## 模型以外的一切

共筆的結論第一條是「context 是最貴的資源」。頁問可以接 Gemini、OpenAI、Anthropic，也可以接自己電腦上的 Ollama。模型可以換，但要給它看多少、斷掉怎麼接、哪些事要擋，換了模型還是得有人設計。

共筆裡有一條式子：Agent = Model + Harness。

想試的話，可以從 [Chrome Web Store](https://chromewebstore.google.com/detail/lehmnfefdojedijepclonkbajnjonnji) 安裝頁問，要自己準備 AI 服務的 API key，或是在本機跑 Ollama。

共筆：[HackMD](https://hackmd.io/@webconf/S1trYGikXx/%2F_J8emfOVRuuTcNn134IFjg)
