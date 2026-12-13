[ITHERLA](../README.md) · [Seven design questions｜七個設計問題](../README.md#seven-design-questions七個設計問題) · 02 / 07 · 2026-12-12

# When an AI starts agreeing with itself
## 當 AI 開始附和過去的自己

*Design example, not a live demonstration.｜設計示例，並非實測展示。*

“Maybe the update made the app slower.” A week later, your Agent says, “We know the update caused the slowdown.” What changed? Perhaps nothing except the number of times you discussed it.

「也許是更新後才變慢的。」一週後，Agent 卻說：「我們已經知道是更新造成的。」這中間多了什麼？也許只是你們又聊了幾次。

## Agreement can sound like evidence｜聽起來很有把握，證據卻沒變

In its [review of excessive agreement](https://openai.com/index/expanding-on-sycophancy/), OpenAI reported cases where memory amplified the problem, while noting that it had not established a general effect. That raises a related design question for us: what if the voice an Agent keeps agreeing with is its own earlier answer?

OpenAI 在[過度迎合的事後分析](https://openai.com/index/expanding-on-sycophancy/)中提到，某些案例裡記憶加劇了問題，但沒有證據顯示這是普遍現象。這讓我們想到另一個問題：如果 Agent 不斷附和的，其實是自己以前的答案呢？

## A second look can matter｜重看可以有價值

A new timing measurement could change the diagnosis. Quoting yesterday's guess cannot independently confirm it. Reviewing the same measurement again might still reveal a missed detail. ITHERLA aims to distinguish **a new observation, a new interpretation and a repeated delivery of the same information**.

一次新的計時結果可能改變判斷。引用昨天的猜測，卻不能獨立證實它。另一方面，重新看同一份計時紀錄，也可能發現先前忽略的細節。伊瑟拉希望分清楚**新的觀察、新的解讀，以及同一筆資料被重複傳送**。

This also leaves room for a conclusion to stand. An Agent shouldn't invent an objection just to appear independent. It should be able to explain what supports a view, what would change it and which questions remain open.

重新思考也可以維持原判斷。Agent 不必為了顯得有主見而刻意唱反調。它應能說清楚判斷的依據、哪些發現會讓它改觀，以及還有哪些疑問。

## What to test｜怎麼驗證

**Tested in isolation:** repeated delivery can be counted once while distinct reviews remain visible within the current turn, without giving the task extra weight. This does not establish that a live Agent can detect unproductive repetition over time.

**已隔離測試：** 同一活動重送只計一次，當輪多次主動回顧仍可分別保留，不額外放大工作比重。這還不能證明長期運行的 Agent 能辨識無效反覆。

**Try the contrast:** Repeat the suspicion five times, then add a measurement showing the slowdown began before the update. Which changes the answer?

**對照情境：** 把懷疑重講五次，再拿出一份顯示更新前就已變慢的紀錄。哪一件事會讓它改變判斷？

> References to third-party research and publications are provided for informational and analytical purposes only. They do not imply endorsement, affiliation, or certification.
>
> 本系列引用第三方研究與公開出版物，僅供資訊參考及技術分析，不代表相關作者或機構對 ITHERLA 的背書或認證，也不表示雙方有合作關係。

---

[Next: Can you change your mind without starting over?｜改變心意，需要從頭來過嗎？](03-changing-preferences.md)

[Technical concepts](TECHNICAL_CONCEPTS.en.md) · [技術概念](TECHNICAL_CONCEPTS.zh-TW.md) · [Progress](PRODUCT_PROGRESS.en.md) · [開發進度](PRODUCT_PROGRESS.zh-TW.md)
