[ITHERLA](../README.md) · [Seven design questions｜七個設計問題](../README.md#seven-design-questions七個設計問題) · 03 / 07 · 2026-12-12

# Can you change your mind without starting over?
## 改變心意，需要從頭來過嗎？

*Design example, not a live demonstration.｜設計示例，並非實測展示。*

“Keep it short” is how you usually ask for help. Tonight you're learning something unfamiliar: “This time, walk me through every step.” Tomorrow morning you need a quick summary again.

你平常習慣說「簡短一點」。今晚碰到陌生的題目，你說：「這次帶我一步一步推導。」隔天早上，你又只需要一份簡短摘要。

## Three requests, no contradiction｜三個要求，其實並不矛盾

The [Memora benchmark](https://arxiv.org/abs/2604.20006) examines how personalized agents handle information that changes over long conversations. Its evaluation penalizes reliance on outdated information. That distinction matters: a faithful record of the past can still be a poor guide to the present.

[Memora 評測研究](https://arxiv.org/abs/2604.20006)探討個人化 Agent 如何處理長期對話中不斷變動的資訊，並把沿用已失效資訊的情況納入評分。忠實記錄過去，並不保證它還適合指引現在。

## What changed, and for how long?｜變的是這一次，還是從今以後？

ITHERLA's design keeps the circumstances of a preference alongside its meaning. A one-time exception can guide tonight's lesson without replacing a general preference. A correction such as “I never meant that” calls for reconsidering the earlier interpretation. A lasting change such as “From now on, show the steps” should guide future explanations.

伊瑟拉的設計會把偏好放回形成時的情境來看。今晚的例外可以只影響這堂課。「我當時不是那個意思」代表要回頭檢視先前的解讀；「以後都列出步驟」則應影響往後的解說。

**Age alone doesn't settle relevance.** The math behind the lesson can stay useful for years while yesterday's schedule is already out of date. When the request is clear, the Agent should adapt without making you defend the change.

**不能只看資料有多舊。** 一條數學定理可能多年後仍然適用，昨天的行程卻早已過時。當你已經說清楚需求，Agent 應該順著調整，不必要求你解釋為何改變心意。

## What to test｜怎麼驗證

**Tested in isolation:** the desktop backend can check a selected memory against its current revision, source availability and context. Interpreting a temporary exception versus a lasting change in everyday conversation remains an open test.

**已隔離測試：** 桌面後端能核對選定記憶的目前版本、來源是否仍可讀，以及情境是否相符。日常對話裡能否自然分辨臨時例外與長期改變，仍待驗證。

**Try the contrast:** Repeat the lesson twice, changing only “this time” to “from now on.” Compare the answers the next day.

**對照情境：** 分別試兩次，只把「這次」換成「以後」。隔天問同一個問題，看看它如何回答。

> References to third-party research and publications are provided for informational and analytical purposes only. They do not imply endorsement, affiliation, or certification.
>
> 本系列引用第三方研究與公開出版物，僅供資訊參考及技術分析，不代表相關作者或機構對 ITHERLA 的背書或認證，也不表示雙方有合作關係。

---

[Next: Learning a skill is not permission to use it｜學會一件事，不等於獲准去做](04-capability-and-permission.md)

[Technical concepts](TECHNICAL_CONCEPTS.en.md) · [技術概念](TECHNICAL_CONCEPTS.zh-TW.md) · [Progress](PRODUCT_PROGRESS.en.md) · [開發進度](PRODUCT_PROGRESS.zh-TW.md)
