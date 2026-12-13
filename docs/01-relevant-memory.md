[ITHERLA](../README.md) · [Seven design questions｜七個設計問題](../README.md#seven-design-questions七個設計問題) · 01 / 07 · 2026-12-12

# When should a memory stay quiet?
## 什麼時候，記得也不必提起？

*Design example, not a live demonstration.｜設計示例，並非實測展示。*

You ask a tutor for a hint about a physics problem. It remembers that you play basketball. A pass across the court could make the problem click. But if you're checking the units in an equation, another basketball story might just get in the way.

你請 AI 提示一道物理題。它記得你愛打籃球，拿傳球當例子，或許能讓你一下就懂。但如果你只是在核對方程式的單位，再聽一次籃球故事，可能就有點煩了。

## What counts as a good memory?｜怎樣才算記性好？

[OP-Bench](https://arxiv.org/abs/2601.13722) examines 1,700 examples of personalization in long conversations. Its authors distinguish irrelevant references, repetition and excessive agreement. A system can recall a perfectly accurate detail and still make the conversation worse.

[OP-Bench 研究](https://arxiv.org/abs/2601.13722)用 1,700 個案例檢視長對話中的個人化，區分了無關引用、重複提及和過度迎合。就算一個細節記得完全正確，用錯時機仍會讓對話變差。

## Relevance has a cost｜每段回憶都會占用注意力

In ITHERLA's design, **keeping a memory, bringing it into the current task and mentioning it aloud are separate choices**. A useful detail might guide the choice of an example without the Agent announcing what it remembers about you. A detail that adds nothing should leave room for the problem in front of you.

伊瑟拉把**保存、帶入當前任務、在回答裡說出來**視為三個不同的選擇。Agent 可以借用你熟悉的經驗來舉例，不必特地說「我記得你喜歡籃球」。如果這段回憶幫不上忙，就把注意力留給眼前的問題。

Similarity alone is a weak guide. Two questions can mention the same sport while asking for very different things. We want the current purpose to guide recall, with emotional associations as supporting context. If an optional memory is unavailable, the Agent should still be able to explain the equation.

光是話題相似還不夠。兩道題都提到籃球，想問的事卻可能完全不同。我們希望以眼前的目的引導回想，情緒聯想則提供輔助。就算找不到那段非必要的回憶，Agent 也應該能繼續解釋方程式。

## What to test｜怎麼驗證

**Tested separately:** selecting and ranking private reflections, and checking whether a proposed reference fits alongside current work. The complete path from ranking to a live reply is still under development.

**已分段測試：** 私人反思的選取、排序，以及加入參考資料後能否容納當前工作。從排序結果一路到真實對話回覆，仍在整合。

**Try the contrast:** Ask for an intuitive explanation, then ask only for a unit check. Does the analogy disappear when it stops helping?

**對照情境：** 先請它用直覺易懂的方式解釋，再請它只核對單位。當比喻不再有幫助時，它能把比喻放下嗎？

> References to third-party research and publications are provided for informational and analytical purposes only. They do not imply endorsement, affiliation, or certification.
>
> 本系列引用第三方研究與公開出版物，僅供資訊參考及技術分析，不代表相關作者或機構對 ITHERLA 的背書或認證，也不表示雙方有合作關係。

---

[Next: When an AI starts agreeing with itself｜當 AI 開始附和過去的自己](02-independent-judgment.md)

[Technical concepts](TECHNICAL_CONCEPTS.en.md) · [技術概念](TECHNICAL_CONCEPTS.zh-TW.md) · [Progress](PRODUCT_PROGRESS.en.md) · [開發進度](PRODUCT_PROGRESS.zh-TW.md)
