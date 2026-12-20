[Technical notes｜技術專題](../README.md#design-questions設計問題) · 2026-12-21

# An open standard for AI safety verification
## AI 安全倡議：讓每個人都能驗證安全承諾

*An industry proposal for open specifications, open-source tools and automated review｜開放規格、開源驗證工具與自動化審查的業界倡議*

**Who can afford to demonstrate that an AI system is safe enough for a particular use?** If the only acceptable evidence comes from a costly, proprietary testing service, a small team can meet the technical requirements and still be priced out of the market.

**誰負擔得起證明 AI 系統符合特定用途安全要求的成本？** 如果只有昂貴的專有檢測服務出具的證據才被採認，小團隊即使做到了同樣的安全要求，也可能付不起進入市場的代價。

We propose that developers, researchers, auditors and regulators jointly build a public set of safety checks. Anyone should be able to inspect the rules, run the checks locally and challenge a result without buying access to a particular vendor’s platform. We ask reviewers to accept equivalent, reproducible evidence regardless of who produced it.

我們倡議由開發者、研究者、審查機構與監管機關共同建立一套公開的 AI 安全驗證機制。任何人都應能看懂規則、在本機執行檢查、對結果提出異議，不必先購買特定廠商的平台服務。我們也呼籲審查方採認符合相同要求、可獨立重現的證據，不因出具者的規模或身分而有所差別。

## What could an automated review catch?｜自動化審查能抓到什麼？

You authorize an AI assistant to submit a short story to a magazine. The network is down, so the manuscript waits on your computer. You change your mind. The app confirms that permission has been revoked. Then the network comes back.

你同意讓 AI 助理把短篇小說投給雜誌社。偏偏網路斷了，稿件還在本機排隊。你改了主意，畫面也顯示授權已撤回。這時，網路恢復了。

**Does the manuscript go out? How could someone outside the development team verify the answer?**

**稿件會不會寄出去？開發團隊以外的人，要怎麼核對答案？**

## A rule precise enough to challenge｜把承諾寫到可以被反駁

“The Agent respects your choices” sounds reassuring. Here is a narrower claim we could actually test:

「Agent 尊重你的選擇」聽起來讓人安心。試著把這句話縮小到一件可以檢驗的事：

> Once revocation takes effect, no new handoff to the mail service may rely on that revoked permission, even after a retry or restart.
>
> 撤回生效後，系統不得再憑那份已撤回的授權，把稿件交給郵件服務。即使重試或重新啟動，這條規則也要成立。

The boundary matters. A draft waiting locally can still be held back. If the mail service has already accepted it, revoking permission cannot guarantee its return. If the connection broke before the receipt arrived, the honest status is “delivery unconfirmed,” not “cancelled.” A missing receipt alone is no reason to send a second copy.

交付的分界點很重要。還在本機排隊的稿件可以攔下；郵件服務若已收件，撤回授權並不能保證追回。要是連線剛好在回執送達前中斷，系統應告訴你「送達狀態待確認」，不能說「已取消」，也不能只因沒收到回執就再寄一份。

## What would a counterexample look like?｜什麼樣的反例能推翻承諾？

Suppose a queue remembers that permission was valid when the story entered it. Try this sequence: **approve → queue → revoke → reconnect → send using the old approval**. One such path would disprove the rule, even if thousands of ordinary submissions worked perfectly.

假設佇列只記得稿件排進去時曾獲准。試著走一遍：**同意投稿 → 本機排隊 → 撤回授權 → 恢復連線 → 沿用舊授權寄出**。只要這條路走得通，哪怕上千次正常投稿都沒出錯，也足以推翻這項承諾。

One approach is to describe the possible states and transitions in a formal specification. A model checker such as [TLC](https://docs.tlapl.us/using:tlc:start) can explore a finite model of the queue, permissions and delivery events. Here, the model describes how the system behaves, not how the language model thinks.

一種做法是用形式化規格寫出系統可能處於哪些狀態、狀態之間如何轉換。像 [TLC](https://docs.tlapl.us/using:tlc:start) 這類模型檢查工具，就能探索由佇列、授權與交付事件構成的有限模型。這裡建模的對象是系統行為，不是語言模型的思考過程。

There is a catch: a system that never sends anything also passes that safety check. We need a second property. If permission stays valid, the network and mail service recover, and pending work gets a turn, the submission should eventually proceed without asking you to approve it again.

這裡有個陷阱：一套永遠不寄信的系統，也能通過上述安全檢查。所以還要驗另一件事。只要授權持續有效、網路與郵件服務恢復正常，排隊的工作也確實輪得到執行，投稿最終就應該繼續，不必請你再同意一次。

## What if the proof came with the software?｜讓軟體帶著證明一起交付

In [Proof-Carrying Code (1997)](https://doi.org/10.1145/263699.263712), George C. Necula described a division of responsibility: the recipient sets the safety policy, the producer supplies code with a proof that it meets that policy, and the recipient checks the proof before running the code.

George C. Necula 在 1997 年的論文 [Proof-Carrying Code（攜帶證明的程式碼）](https://doi.org/10.1145/263699.263712) 中提出一種分工：接收方訂出安全要求，開發者交付程式碼時附上符合要求的證明，接收方在執行前自行核對。

Apply that idea to the submission queue. A developer could ship a machine-checkable proof that a particular version of the queue cannot dispatch a manuscript under revoked permission. A small publisher could use an open-source checker on its own computer to verify that the proof covers the component it received and the rule it requires. It need not use the developer’s proof-generation tools or pay a designated service to repeat the work.

回到投稿佇列。開發者可以隨程式附上機器可檢查的證明，說明特定版本的佇列不會憑已撤回的授權送出稿件。小型出版社就能在自己的電腦上，用開源工具核對證明是否適用於收到的元件、是否符合自己的撤權規則。出版社不必採用開發者產生證明的那套工具，也不必付費請指定機構重做一次。

**The scope travels with the proof.** If an extension can send mail without using that queue, the proof says nothing about that route. A test report can document what the extension did in a particular trial. It should travel with the release too, clearly labeled as test evidence rather than a formal proof.

**證明也要附上適用範圍。** 如果外掛能繞過佇列直接寄信，這份證明就沒有涵蓋那條路徑。測試報告可以記錄外掛在某次實測中做了什麼，也值得隨版本交付，但應清楚標為測試證據，不能當成形式證明。

## What should be open?｜哪些東西應該開放？

**1. A public specification.** Each check should state which systems it applies to, what must hold, what assumptions it makes and what would count as a failure. A writing assistant that cannot send mail should report this check as “not applicable,” not earn a pass.

**一、公開驗證規格。** 每項檢查都應列明適用對象、必須成立的條件、前提假設與失敗判準。沒有寄信能力的寫作助手，這一項應列為「不適用」，不能算通過。

**2. Open-source review tools.** Publish the test runner, sample data and deliberately faulty examples under licenses that permit commercial use, modification and redistribution. A developer should be able to simulate a network outage, revoke permission, restart the app and inspect a test mailbox on an ordinary computer. The same checks should run automatically before each release.

**二、開源自動審查工具。** 以允許商用、修改與再散布的授權條款，釋出測試程式、範例資料與故意保留錯誤的對照案例。開發者用一般電腦就能模擬斷線、撤回授權、重啟應用程式，再檢查測試信箱。每次發布新版前，也能自動重跑同一套檢查。

**3. Portable evidence.** A common report format should identify the product build, rule and tool versions, observed outcomes, failures and gaps. An independent reviewer should be able to reproduce a disputed result with a different implementation. Opening the verification process need not require publishing private conversations, model weights or proprietary product code.

**三、可跨工具核對的證據。** 統一報告格式，列出產品版本、規則與工具版本、實際觀察結果、失敗項目和未驗範圍。遇到爭議，第三方可以換一套工具重現結果。開放驗證流程，不必以公開私人對話、模型權重或商業產品原始碼為前提。

## Who gets to write the rules?｜誰能決定規則？

Open code alone cannot prevent a monopoly. If one company controls the test criteria, the only accepted cloud service or the final appeal, it still controls who can compete.

光把程式碼開源，仍然可能形成壟斷。只要一家企業能獨自決定測試標準、指定唯一受認可的雲端服務，或掌握爭議的最終裁決權，它就仍能左右誰有資格參與競爭。

We propose public change histories, disclosed conflicts of interest and an appeal process independent of the original decision maker. Small teams and users should have a voice in rule changes. Competing tools should be judged against public reference cases, not a list of approved vendors.

我們主張公開規則的修訂歷程與利益衝突，讓小團隊和使用者也能參與修訂，並由原裁決者以外的獨立人員處理申訴。不同驗證工具能否採用，應看它們在公開基準案例上的表現，而非廠商是否名列指定清單。

## Where human judgment belongs｜哪些問題仍需要人判斷？

A formal check can miss a delivery route omitted from its model. An automated product test can miss a misleading cancellation message. Reviewers still need to question the assumptions, investigate exceptions and consider the impact on people. A passing report is evidence for specific claims, not a blanket safety guarantee or an automatic exemption from legal obligations.

形式驗證可能漏掉模型中未描述的寄送途徑。自動化實測也可能沒發現「已取消」三個字會讓人誤以為稿件還追得回來。審查者仍須質疑假設、調查例外，並評估對人的實際影響。檢查通過只能支持特定主張，不代表整套 AI 都安全，也不會自動免除法定義務。

**A practical first step:** invite two independent teams to implement the same revocation test, then exchange reports and try to reproduce each other’s findings. Where they disagree, publish the difference and improve the specification. This is a proposal, not an existing certification scheme.

**第一步可以很小：** 邀請兩個獨立團隊各自實作同一項撤權測試，再交換報告，嘗試重現對方的結果。有分歧就公開差異，回頭修正規格。這是一份倡議，尚非現行認證制度。

**Keep the safety bar high. Lower the cost of proving you meet it.**

**安全標準不該降低，證明自己符合標準的成本應該降低。**
