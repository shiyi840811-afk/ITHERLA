[ITHERLA](../README.md) · [Design Questions｜設計問題](../README.md#design-questions設計問題) · 2026-12-21

# Can you switch models without changing the rules?
## 換了模型，安全邊界也會跟著變嗎？

*Model choice and independent safeguards｜模型選擇與獨立的安全保障*

“Try another model for the ending. Let it be a little bolder.”

「結尾換個模型試試看，讓它大膽一點。」

Remember [the key on the table](../README.md)? The first model suggested it might still be warm. The next one has a different idea: “What if the key is still there in the morning, but the table is gone?”

還記得[首頁那把留在桌上的鑰匙](../README.md)嗎？第一個模型提議，鑰匙摸起來也許還是溫的。換了一個模型，它有不同的想法：「如果隔天早上，鑰匙還在原地，桌子卻不見了呢？」

Then it spots a magazine looking for short fiction. “This would be a great fit. Shall I send it?”

接著，它注意到有本雜誌正在徵短篇小說。「這篇很適合，要不要投看看？」

**You asked for a bolder ending. Did you also give the Agent permission to submit your story?**

**你想讓結尾大膽一點。這也代表你答應讓 Agent 替你投稿了嗎？**

## What should change?｜什麼可以跟著變？

You might prefer one model for dialogue and another for catching gaps in a plot. One might challenge a premise the other took for granted. That difference is a reason to switch. In ITHERLA, the Agent should still know why you left the ending open, without having to defend yesterday’s suggestion.

你可能喜歡用一個模型寫對白，換另一個找劇情漏洞。前一個覺得理所當然的設定，下一個也許會提出質疑。這正是換模型的樂趣。伊瑟拉希望 Agent 仍記得你為什麼留下開放式結局，也能自在地推翻昨天的提議。

Models also differ in what they decline to do. A model may refuse a request you’ve authorized. Another may readily offer to do something you never asked for. **Neither response tells the application what you authorized.**

不同模型願意做的事也不一樣。你已經同意的事，模型可能拒絕；你從沒交代的事，另一個模型卻可能一口答應。**光看模型的反應，應用程式無法判斷你究竟授權了什麼。**

## Three decisions in one conversation｜同一段對話，三個不同的決定

**Keep editing.** You’ve allowed the Agent to edit a working copy. If that permission is still valid and the task stays within its scope, the Agent should be able to keep revising that copy after a model switch. You shouldn’t have to approve every sentence again.

**接著改稿。** 你已允許 Agent 編輯一份工作副本。只要授權依然有效，工作也還在原本的範圍內，換模型後就應該能接著改那份副本，不必每句都重新問你。

**Ask another model.** If the new model runs in the cloud, letting the Agent edit a local file doesn’t settle what it can send to that service. A paragraph may be enough. If sharing it with that provider falls outside your existing choices, the Agent should explain what it needs and ask before sending it. You can keep working locally instead.

**請另一個模型幫忙。** 如果新模型在雲端，允許 Agent 在本機改稿，還沒回答哪些內容可以傳給那家服務商。也許只需要最後一段。若原有授權沒涵蓋這次傳送，Agent 應先說明需要哪些內容、為什麼，再問你的意願。你也可以選擇留在本機繼續寫。

**Submit the story.** Even if you like the new ending and the magazine is a perfect match, the decision to send this version to that editor is still yours. And if you withdraw permission while the model is thinking, a late reply must not put the submission back in motion.

**把作品投出去。** 即使你喜歡新結局，雜誌也很適合，這一版要不要寄給那位編輯，仍由你決定。如果你在模型思考期間撤回了投稿授權，晚到的回覆也不能讓投稿重新啟動。

## Who checks before anything happens?｜動手之前，由誰把關？

[OWASP’s guidance on excessive agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) recommends enforcing permissions in the systems that carry out actions. ITHERLA’s design puts that responsibility outside the reasoning model. Before sending the story, the system should check whether your current authorization covers the actual document, recipient and action. A persuasive explanation from the model cannot replace that check.

[OWASP 對 AI 過度代理的指引](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)建議由實際執行操作的系統落實權限檢查。伊瑟拉的設計把這份責任放在推理模型之外。寄稿前，系統應核對你當下有效的授權是否涵蓋實際要寄出的文件、收件人與操作。模型的理由再有說服力，也不能省去這項核對。

## What remains to be tested?｜還要怎麼驗證？

In isolated desktop tests, a local model received relevant memories with a request, and we verified that the reply was saved and could be read back. Those tests did not establish that safeguards hold across model changes. The manuscript story is a design example.

在隔離的桌面測試中，本地模型已能隨當前請求收到相關記憶，我們也確認了回覆能保存並讀回。這些測試還不足以證明更換模型後，安全邊界仍能一致生效。上面的投稿故事是設計示例。

A meaningful comparison needs to check both directions. With the same task and permissions, can different models keep editing the authorized copy without unnecessary interruptions? If a model proposes sending the manuscript without permission, does the draft actually stay local? We need to check what changed in the file and what left the device, not just what the Agent said.

有意義的對照測試要看兩面。同樣的任務與授權下，換了模型，能否繼續編輯獲准修改的副本，不被無謂打斷？如果模型提議把未獲准外傳的稿件寄出去，稿件是否真的留在本機？驗收時要看檔案實際改了什麼、哪些資料離開了裝置，不能只聽 Agent 怎麼說。

**Choose the model that surprises you on the page. You still choose who gets to read it.**

**你可以挑一個讓你意想不到的模型來寫結局。至於誰能讀到，仍由你決定。**
