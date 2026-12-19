[ITHERLA](../README.md) · [Design Questions｜設計問題](../README.md#design-questions設計問題) · 2026-12-13 · Updated / 更新：2026-12-20

# Can an Agent remember without having to stay awake?
# Agent 能否不必永遠保持清醒，依然記得過去？

It's late. You asked your Agent to send a draft to your editor. Before a reply comes back, you shut down your computer. Do you have to wait for the Agent to finish? And tomorrow, how will it know whether to send the draft again?

夜深了。你請 Agent 把稿件寄給編輯，寄信服務還沒回報結果，你就準備關機。你得等 Agent 忙完才能走嗎？明天開機時，它又怎麼知道該不該再寄一次？

**You decide when to stop. The system is responsible for keeping track of what it can confirm.**

**你決定何時停止。系統負責記清楚，哪些事已經做完，哪些還不能確定。**

## What happens when you stop?｜當你決定停止時，系統會怎麼做？

These are design goals. The engineering note below distinguishes isolated tests from desktop behavior still to be verified.

下表是設計目標。文末列出已在隔離環境測試的部分，以及仍待驗證的桌面行為。

| Situation｜情況 | Design principle｜處理原則 |
| --- | --- |
| Interrupt an operation<br>中斷操作 | Return control immediately. Stop pending input without resetting the conversation.<br>立即交還操作權，停止尚未送出的操作指令，保留對話脈絡。 |
| Autonomous rest<br>自主休眠 | Consider ongoing work, interaction and resource pressure. Silence alone doesn't mean the Agent is free to rest.<br>綜合工作進度、互動情境與資源負載判斷。使用者沒說話，不代表手上的工作可以暫停。 |
| Normal shutdown<br>正常關機 | Stop accepting new work and use only the time available to save essential progress. No model approval is required.<br>停止接收新工作，只在系統允許的時限內保存必要進度，不必取得模型同意。 |
| Unfinished work<br>工作尚未完成 | Save a place to pick up later when possible. Never make finishing the task a condition for exit.<br>盡可能留下可續接的進度，不把完成任務當成退出條件。 |
| Power loss or crash<br>斷電或當機 | Start from the latest verified save. Mark any gap rather than guessing what happened.<br>從最近一次可驗證的保存點復原。無法確認的進度保留為缺口，不靠猜測補齊。 |
| Restart<br>重新啟動 | Check what actually happened, what you want now and which permissions still apply before continuing affected work.<br>先核對實際結果、當前意圖與仍有效的授權，再判斷受影響的工作該如何繼續。 |
| Repeated restarts<br>連續異常重啟 | Keep unresolved items on record. Restarting again is neither proof of completion nor a reason to repeat an action.<br>保留未核實的事項。多重開幾次，既不能證明工作已完成，也不是重做一次的理由。 |

## Can I leave now?｜現在可以關機嗎？

Yes. “May the computer shut down?” and “Did we save everything we needed?” are different questions. The Agent has no veto over the first. If time runs out, the system must be honest about the second.

可以。「電腦能不能關機」和「該保存的進度是否都已存好」是兩個問題。Agent 對前者沒有否決權。時間到了仍未存妥，系統就得如實反映後者。

You can also take back the keyboard and keep talking. A conversation doesn't have to end just because you want to finish a paragraph yourself.

你也可以只收回鍵盤，自己把最後一段寫完。這時你們仍然可以繼續聊那篇稿子。

## Was the draft sent?｜稿件寄出去了嗎？

Suppose the mail service accepted the message just before the power went out. The confirmation never reached your computer. If the Agent treats “no reply” as “not sent,” your editor could get two copies.

假設斷電前，寄信服務已經接受了寄件請求，只是確認訊息沒來得及傳回電腦。如果 Agent 把「沒收到回覆」當成「沒寄出去」，編輯就可能收到兩封一樣的信。

The first step is to check the original send, not send again. If the result is still unclear, leave that action pending. You can keep working on the next chapter. A permission that still covers the work needn't be requested again, and a saved instruction can't revive an expired permission.

重啟後，應先在授權範圍內查原本那次寄件的結果，而不是再寄一次。若仍無法確認，就先擱置這筆寄件，你和 Agent 仍能繼續討論下一章。仍然有效且涵蓋當前工作的授權不必重問；已經失效的授權，也不會因為記得昨天的指令就重新生效。

<a id="backup-and-replication"></a>
## Where does a backup end and self-replication begin?｜備份與自我複製的界線在哪裡？

Before you shut down, you say, “Back up my draft to the laptop.” Tomorrow, you expect to find the draft there. Would you also expect another copy of the Agent to be running on the laptop, trying to send that email?

關機前，你說：「幫我把稿件備份到筆電。」隔天打開筆電，你會期待看見那份稿件。可是，你也會預期另一個 Agent 副本已經在筆電上運行，還在嘗試寄出昨晚那封信嗎？

**Continuity does not justify self-expansion.** ITHERLA's design separates three questions:

**維持任務連續性，不是 Agent 自行擴張的理由。** 伊瑟拉的設計把這件事拆成三個問題：

**1. What did you authorize?** A request to preserve work can justify saving progress within the agreed scope. It does not, by itself, authorize the Agent to create, deploy or start an independently running copy of itself. An urgent deadline doesn't change that scope.

**1. 你授權了什麼？** 為了避免工作遺失，Agent 可以在原有授權範圍內保存進度。光憑這個目標，Agent 不能自行建立、部署或啟動能獨立運行的副本。即使截稿時間快到了，授權範圍也不會因此擴大。

**2. What do the steps add up to?** Different tools may each handle one part of a task. The design calls for checking their combined effect before the next step would put an independent copy in place. If that exceeds the authorization, stop that step. An independent, authorized backup can still finish.

**2. 各個步驟合起來，會造成什麼結果？** 同一件工作可能交給好幾個工具分頭完成。按照設計，系統要把已完成的步驟和下一步放在一起評估。如果下一步會形成可獨立運行的副本，卻超出原有授權，就在這一步之前停下。已獲准、可以獨立完成的備份仍可繼續。

**3. What carries over to another device?** You can choose to migrate your data, set up another device or create another Agent. Restoring a memory of the email request does not transfer permission to send it. The destination must check which permissions apply there. A valid grant that already covers the work needs no extra prompt, and a copy cannot resume an operation you stopped.

**3. 換到另一台裝置，哪些東西會跟著過去？** 你可以選擇遷移資料、在多台裝置上使用系統，或建立另一位 Agent。還原「昨晚請我寄稿」這段記憶，不會把寄信權限一起帶過去。新裝置要核對當地仍適用的授權；已有有效授權涵蓋這件事，就不必重問。你已中斷的操作，也不能換個副本就自行接著做。

## What we've tested｜工程驗證範圍

Isolated tests cover incomplete saves, pending work surviving two restarts, and checking a recorded outcome without automatically resuming the action. The email story illustrates the design, not a live email integration test.

隔離測試涵蓋保存不完整時的判定、連續兩次重啟後仍保留待查事項，以及核對既有結果時不自動恢復執行。寄稿故事是設計示例，並非實際串接郵件服務的測試。

In isolated governance tests, urgency, unfinished work and the goal of preserving data could not grant additional permissions. Recognizing unauthorized self-replication across a sequence of tool calls still needs implementation and end-to-end testing.

治理核心的隔離測試已確認，緊急訊號、任務尚未完成或保存資料的需求，都不能單獨成為擴權依據。跨工具追蹤多步操作的累積後果、辨識未經授權的自我複製，仍待實作與端到端驗證。

We still need to verify the complete desktop flow under operating system shutdown deadlines, interrupted writes and real power loss. Progress that never reached storage can be lost.

完整的桌面流程仍須在作業系統限時關機、寫入中斷與實際斷電等情況下驗證。來不及寫入儲存裝置的進度，仍可能遺失。

Continuity should come from recoverable state, not uninterrupted execution.

持續性應建立在可復原的狀態上，而不是永不中斷的運行。

**Pursuing a goal does not give an Agent the authority to keep itself running or create copies of itself.**

**Agent 可以追求目標，但不能因此取得決定自身存續與擴張的權力。**

---

[Back to the first note: When should a memory stay quiet?｜什麼時候，記得也不必提起？](RELEVANT_MEMORY.md)

[Back to ITHERLA｜回到首頁](../README.md) · [Progress](PRODUCT_PROGRESS.en.md) · [開發進度](PRODUCT_PROGRESS.zh-TW.md)
