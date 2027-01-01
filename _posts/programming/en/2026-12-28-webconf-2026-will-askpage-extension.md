---
layout: single
title: "AskPage (頁問) by Will 保哥: Ask Any Web Page Questions in Chrome, or Have It Do Things for You"
date: 2026-12-28 09:00 +0800
category: programming
author: Marvin Lin
tags: [WebConf, AI, AI Agent, Chrome Extension, Conference Notes]
lang: en
summary: "AskPage (頁問) is a Chrome extension made by Will 保哥. You can ask AI what the page in front of you is about, or have it fill in forms, click buttons and change the layout. This post covers how to use it, why it is designed this way, and what to know before using agent mode."
description: "AskPage (頁問) is a Chrome extension made by Will 保哥. You can ask AI what the page in front of you is about, or have it fill in forms, click buttons and change the layout. This post covers how to use it, why it is designed this way, and what to know before using agent mode."
---

[AskPage](https://chromewebstore.google.com/detail/lehmnfefdojedijepclonkbajnjonnji) (頁問, roughly "ask the page") is a Chrome extension made by Will 保哥. Open a web page, press `Ctrl+Shift+Y` (`Command+Shift+Y` on a Mac), and a dialog pops up where you can ask AI about the page directly. It can also act for you: fill in forms, click buttons, or switch the page to dark mode.

Will's WebConf talk was about how this extension was built. Its title translates as "The Secrets Behind AskPage: Lessons from Building My Own Harness". [Shared notes for this talk (in Chinese)](https://hackmd.io/@webconf/S1trYGikXx/%2F_J8emfOVRuuTcNn134IFjg)

## Start by asking questions

You can install AskPage from the Chrome Web Store. The [source code](https://github.com/doggy8088/ask-page-extension) is on GitHub, and Edge and Safari are supported too. It has no AI backend of its own, so the first time you use it, you choose an AI service and enter your own API key. It works with Gemini, OpenAI and Anthropic, and also with Ollama running on your own computer.

Once it's set up, the simplest way to use it is inquiry mode:

- Just type a question, for example "Explain this paragraph in three sentences".
- Select some text before opening the dialog, and the AI focuses on what you selected.
- Type `/summary` to summarize the whole page.
- Press "Screenshot" to send what's on your screen along with the question. You can also mark the part you want to ask about first.

You can also save prompts you use often as your own skills, then run them by typing `/skill-name`.

## Switch to agent mode and have it act

Inquiry mode only answers. To have it operate the page, you switch to agent mode. The examples in the shared notes include removing a button, changing the theme to dark mode, rounding corners and swapping a logo. The project's README also has more everyday uses, such as "fill in every field with fake data".

One part of the shared notes says AskPage is neither a crawler nor RPA. RPA steps are written in advance, while AskPage has the model look at the page as it is now and decide the next step itself. If the site is redesigned, it just looks at the page again. It works in the tab you're looking at, so it can also operate sites you're already logged in to.

If you want it to run JavaScript to change a page, newer versions of Chrome also need you to turn on Allow User Scripts on the extension's details page.

## How it looks at a web page

The most obvious approach is to hand the model the page's entire HTML. Will measured four web pages. These are the numbers from the slide, in estimated tokens:

| Web page | Filtered HTML | AX Tree (URLs removed) | Main content as plain text |
| --- | ---: | ---: | ---: |
| Wikipedia (Chinese), "JavaScript" | 96,361 | 28,659 | 9,900 |
| GitHub microsoft/vscode | 67,668 | 5,767 | 1,971 |
| iThome home page | 27,424 | 6,776 | 4,677 |
| MDN "Your first form" | 7,073 | 10,574 | 2,764 |

For the Wikipedia page, the filtered HTML alone is more than 96,000 tokens. And agent mode doesn't stop after one question. According to the slide, the tool loop runs for up to 50 rounds, and each round would send that whole pile of HTML again.

So AskPage's agent mode doesn't send the entire HTML. It sends a compact snapshot instead. The snapshot's format is based on the AX Tree (Accessibility Tree), which is the web page as a screen reader "hears" it: the `div` and `span` elements used for layout are gone, and the links, buttons and input fields stay. Each of those gets a number, which AskPage calls a ref.

```text
textbox "Keyword" e11
button "Submit" e12
```

To click a button, the model only has to say "click `e12`". It doesn't have to piece together a CSS selector from the HTML. The snapshot also has a size limit, 8,000 tokens by default. In the table above, the AX Tree for the MDN page is actually larger than its HTML. The project's docs explain that the long navigation list in the sidebar was counted too. So the snapshot collapses blocks like navigation first, and the model uses a tool to open them when it needs to.

## What happens when a click leaves the page

AskPage's agent loop loads with the web page and disappears with it. The upside is that it sits right next to the DOM, so reading and writing are direct. The cost is that when the model clicks a link and the page navigates away, the loop is gone.

So before each tool runs, AskPage writes the conversation down first. On the next page of the same site, when you open the dialog again, the earlier conversation is still there, unfinished steps are marked "Stopped", and you can keep asking from that point. Will's takeaway is to design for interruption as a normal path.

## What to know before using agent mode

First, when you send a question, the page's content goes to the AI service you chose along with it. It can see pages you're logged in to, so before you open it in your inbox or a company admin page, think about whether what's on that page can be sent out.

Second, it doesn't stop to ask you before it acts. The shared notes record one line: "A prompt is not a trust boundary." In other words, writing "don't submit the form" in a prompt is not a safeguard. To really block something, you have to block it at the layer where tools are executed. AskPage already sorts its tools by risk level: reading the page is read-only, clicking and filling in forms count as having external side effects, and running JavaScript is high impact.

It also has two modes ready: `observe` only labels the risk and blocks nothing, and `enforce` blocks anything that hasn't been approved. But according to the [project's docs (in Chinese)](https://github.com/doggy8088/ask-page-extension/blob/main/docs/GOVERNED_TOOL_EXECUTION.md), it still runs in `observe` for now, and the approval screen isn't connected yet.

## Everything outside the model

Will calls all of these things outside the model the harness: how much the model gets to see, which tools it can use, how to pick up after an interruption, and what to block. The shared notes have a formula for it: Agent = Model + Harness.

You can change the model AskPage uses at any time. After you do, the snapshot, the refs and the conversation history all work the same way.

Shared notes: [HackMD](https://hackmd.io/@webconf/S1trYGikXx/%2F_J8emfOVRuuTcNn134IFjg)
