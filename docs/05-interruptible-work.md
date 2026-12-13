[ITHERLA](../README.md) · [Seven design questions｜七個設計問題](../README.md#seven-design-questions七個設計問題) · 05 / 07 · 2026-12-12

# Fewer approval prompts, more control
## 少一點確認，多一點掌控

*Design example, not a live demonstration.｜設計示例，並非實測展示。*

“Sort the photos from this weekend into albums.” You don't want to approve every photo. Halfway through, you notice that two trips have been mixed together. Now you want the work to stop immediately, without losing the conversation.

「幫我把週末拍的照片整理成相簿。」你不想每張都按一次同意。整理到一半，你發現兩趟旅行的照片混在一起。這時你希望它馬上停手，但還能繼續跟你討論。

## Two ways to supervise｜監督有不同的節奏

In [Anthropic's study of Agent autonomy](https://www.anthropic.com/research/measuring-agent-autonomy), more experienced Claude Code users were more likely to allow automatic approval and also more likely to interrupt the Agent. This observation comes from a coding tool. Whether the same pattern holds in everyday desktop use is a question worth testing.

[Anthropic 的 Agent 自主性研究](https://www.anthropic.com/research/measuring-agent-autonomy)觀察到，較有經驗的 Claude Code 使用者更常允許自動批准，也更常主動中斷 Agent。這是程式開發工具裡的觀察，日常桌面使用是否也如此，值得另外驗證。

## What should stop?｜中斷的到底是什麼？

Our design goal is to make the plan visible before consequential work begins. Routine steps within a valid request can proceed together. If the task shifts from grouping photos to deleting originals or sharing an album, the Agent needs to check whether that new consequence is covered.

我們希望在有實際影響的操作開始前，讓你知道 Agent 準備做什麼。有效委託內的例行步驟可以接續完成。若從整理相簿變成刪除原檔或對外分享，就要核對新的後果是否仍在授權範圍內。

**Stopping control should leave the conversation intact.** On interruption, no new changes should start. For an operation already in flight, the Agent should distinguish what completed, what was cancelled and what still needs checking. A late reply should never restart the work by itself.

**讓它停手，還能繼續聊。** 中斷後不應再開始新的變更。對已在進行的操作，Agent 應說明哪些完成、哪些取消、哪些還要確認。即使先前的回覆晚到了，也不能因此自行恢復操作。

## What to test｜怎麼驗證

**Tested in isolation:** valid authorization can survive a restart without another prompt under the same conditions. That is separate from resuming interrupted actions. Full desktop takeover and safe interruption during real operations still need hands-on testing.

**已隔離測試：** 在條件相符時，仍有效的授權可以跨重啟延續，不必再問一次。這和自動恢復被中斷的操作是兩回事。實際操作中的安全中斷與使用者接手，仍待真人驗收。

**Try the contrast:** Interrupt halfway through, then ask “Where were we?” The Agent should explain the state of the albums without moving another photo.

**對照情境：** 中途喊停，再問「剛剛做到哪了？」它應該能說明相簿狀態，而不繼續搬動照片。

> References to third-party research and publications are provided for informational and analytical purposes only. They do not imply endorsement, affiliation, or certification.
>
> 本系列引用第三方研究與公開出版物，僅供資訊參考及技術分析，不代表相關作者或機構對 ITHERLA 的背書或認證，也不表示雙方有合作關係。

---

[Next: Did it actually happen?｜它真的做完了嗎？](06-verifiable-actions.md)

[Technical concepts](TECHNICAL_CONCEPTS.en.md) · [技術概念](TECHNICAL_CONCEPTS.zh-TW.md) · [Progress](PRODUCT_PROGRESS.en.md) · [開發進度](PRODUCT_PROGRESS.zh-TW.md)
