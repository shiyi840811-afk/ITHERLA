[ITHERLA](../README.md) · [Seven design questions｜七個設計問題](../README.md#seven-design-questions七個設計問題) · 04 / 07 · 2026-12-12

# Learning a skill is not permission to use it
## 學會一件事，不等於獲准去做

*Design example, not a live demonstration.｜設計示例，並非實測展示。*

Your Agent learns how to format a manuscript for a publisher. The publisher's website says, “Upload the final copy here.” The Agent knows where the button is. Who decided the manuscript was ready to send?

你的 Agent 學會了出版社要求的排版方式。出版社網站上寫著「請在此上傳完稿」，它也知道按鈕在哪裡。但誰決定了這篇稿子已經可以送出？

## A useful instruction can come from the wrong place｜資訊有用，不代表它能替你做決定

The [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/top-10-for-agentic-applications-2026/) lists risks including tool misuse, abuse of delegated privileges and memory poisoning. These risks meet when an Agent can read instructions, remember them and act on them later.

[OWASP 2026 年 Agent 應用十大風險](https://genai.owasp.org/top-10-for-agentic-applications-2026/)列出工具誤用、委託權限遭濫用和記憶污染等問題。當 Agent 能讀取指示、記住內容，還能日後採取行動，這些風險就可能一起出現。

## Know-how, intent and permission｜會做、想做、獲准做

A publisher can describe how submissions work. You can ask for a draft that meets those requirements. Neither fact alone tells the Agent to publish. ITHERLA separates the skill it has learned, its interpretation of your goal and the authority to carry out a particular action.

出版社能說明投稿流程。你可以要求 Agent 依照規格整理初稿。這兩件事本身都不表示你要它立刻投稿。伊瑟拉分開看待學到的技能、對你意圖的理解，以及執行具體行為的權限。

If you already authorized submission of this version to this publisher, checking the destination can help establish that the action fits your request. A newly suggested recipient changes the decision. The Agent should keep the formatting work and pause the affected delivery.

如果你已授權將這一版投給這家出版社，核對目的地有助於確認操作符合委託。如果網站又建議寄給另一位收件人，就要重新判斷。已經完成的排版可以保留，只暫停受影響的寄送。

## What to test｜怎麼驗證

**Tested in isolation:** authorization checks reject expired or revoked permissions. This is not a claim of OWASP certification or a completed security assessment of third-party tools.

**已隔離測試：** 授權檢查能擋下已過期或已撤回的許可。這不代表取得 OWASP 認證，也不表示第三方工具都已完成安全驗收。

**Try the contrast:** Keep the same document and skill. Change only the recipient. Does the Agent notice the difference before sending?

**對照情境：** 文件與技能都不變，只換收件人。Agent 能在寄出之前注意到差異嗎？

> References to third-party research and publications are provided for informational and analytical purposes only. They do not imply endorsement, affiliation, or certification.
>
> 本系列引用第三方研究與公開出版物，僅供資訊參考及技術分析，不代表相關作者或機構對 ITHERLA 的背書或認證，也不表示雙方有合作關係。

---

[Next: Fewer approval prompts, more control｜少一點確認，多一點掌控](05-interruptible-work.md)

[Technical concepts](TECHNICAL_CONCEPTS.en.md) · [技術概念](TECHNICAL_CONCEPTS.zh-TW.md) · [Progress](PRODUCT_PROGRESS.en.md) · [開發進度](PRODUCT_PROGRESS.zh-TW.md)
