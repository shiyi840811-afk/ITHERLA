[ITHERLA](../README.md) · [Six design questions｜六個設計問題](../README.md#six-design-questions六個設計問題) · 06 / 06 · 2026-12-12

# Did it actually happen?
## 它真的做完了嗎？

*Design example, not a live demonstration.｜設計示例，並非實測展示。*

You ask an Agent to save your notes. The app closes before the confirmation appears. When you reopen it, should the Agent save again, announce success, or check what actually happened?

你請 Agent 儲存筆記，確認訊息還沒出現，程式就關了。重新開啟後，Agent 該再存一次、直接說已完成，還是先看看剛才到底發生了什麼？

## A record and a verdict are different｜有紀錄，還要能判讀

In [LangChain's State of Agent Engineering survey](https://www.langchain.com/resources/state-of-agent-engineering), nearly 89% of respondents reported using observability, while 52% reported using evaluations. The distinction matters on a personal computer too: a log can tell you a request was sent without telling you whether the intended result exists.

在 [LangChain 的 Agent 工程調查](https://www.langchain.com/resources/state-of-agent-engineering)中，近 89% 的受訪者表示已採用可觀測性工具或做法，採用評估機制的則有 52%。這兩件事在個人電腦上也有差別：紀錄可以顯示請求已送出，卻未必能證明你要的結果已經存在。

## What a useful answer looks like｜使用者真正需要的答案

In the notes example, a useful answer might be: “I found the saved version with your last paragraph. I didn't create another copy.” If the available record only shows that a save was requested, the honest answer is that the outcome is still unknown.

以筆記為例，有用的回答可能是：「我找到了包含最後一段的版本，沒有再存一份。」如果只查到曾經要求儲存，就應該說明結果還不確定。

We want ITHERLA to distinguish **what was requested, what was attempted and what can be confirmed**. An explanation should show the relevant result and remaining uncertainty without exposing private content or asking you to interpret a page of system logs.

我們希望伊瑟拉分清楚**你交代了什麼、系統嘗試了什麼，以及哪些結果可以確認**。說明應讓你看見相關結果與尚未確定之處，不必攤開私人內容，也不必讓你自己讀完一整頁系統紀錄。

## What to test｜怎麼驗證

**Tested in one narrow setting:** after reopening, the memory subsystem can match an earlier write request to its recorded outcome without writing again. This does not establish recovery for arbitrary files or external services. A user-facing activity view remains planned.

**已在限定範圍測試：** 記憶系統重開後，能核對原先的寫入請求與已有結果，不必重新寫入。這不代表任意檔案或外部服務都能這樣復原。供使用者查看的行為面板仍在規劃中。

**Try the contrast:** Lose the confirmation after a successful save, then repeat the test with no verifiable result. Can the Agent tell the difference without creating a duplicate?

**對照情境：** 一次是儲存成功但通知遺失，另一次則查不到可驗證的結果。Agent 能分清楚兩者，又不多存一份嗎？

> References to third-party research and publications are provided for informational and analytical purposes only. They do not imply endorsement, affiliation, or certification.
>
> 本系列引用第三方研究與公開出版物，僅供資訊參考及技術分析，不代表相關作者或機構對 ITHERLA 的背書或認證，也不表示雙方有合作關係。

---

[Back to the first note: When should a memory stay quiet?｜什麼時候，記得也不必提起？](01-relevant-memory.md)

[Technical concepts](TECHNICAL_CONCEPTS.en.md) · [技術概念](TECHNICAL_CONCEPTS.zh-TW.md) · [Progress](PRODUCT_PROGRESS.en.md) · [開發進度](PRODUCT_PROGRESS.zh-TW.md)
