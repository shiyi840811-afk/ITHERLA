# ITHERLA 伊瑟拉

**A local-first AI companion for everyday life · In development**  
**本地優先的生活數位夥伴 · 開發中**

[Documentation · 文件索引](#documentation文件索引)　/　[Progress](docs/PRODUCT_PROGRESS.en.md) · [開發進度](docs/PRODUCT_PROGRESS.zh-TW.md)　/　[Partnerships & sponsorship · 合作與贊助](mailto:itherla.project@gmail.com)

## What if you could switch models without starting over?
**換了模型，還能跟昨天的夥伴接著聊嗎？**

*An example of the experience we're designing, not a transcript from a live product.*  
*以下是設計中的互動示例，並非產品實測對話。*

<img align="left" src="docs/quote-rule.svg" width="4" height="128" alt="">

**Yesterday, you:** “Let's leave the ending open. I want readers to decide whether she came home.”

**Today, after switching models, you:** “Can we pick up where we left off?”

**ITHERLA:** “We left her key on the table. You wanted the ending open, so here's a thought: what if the key is still warm?”<br clear="left">

<img align="left" src="docs/quote-rule.svg" width="4" height="104" alt="">

**昨天的你：**「結局先別寫死。她到底有沒有回家，我想留給讀者自己猜。」

**今天，換了模型的你：**「我們昨天寫到哪了？」

**伊瑟拉：**「寫到桌上那把鑰匙。你想留點懸念，我想到一個細節：如果那把鑰匙摸起來還是溫的呢？」

The detail worth remembering is **why you left the ending open**. If you change your mind tomorrow, your companion should be able to change course with you. That's the kind of continuity we're building into ITHERLA.

我們希望伊瑟拉記得的，除了那把鑰匙，還有**你為什麼想留下懸念**。如果明天你想給故事一個明確的結局，它也該能跟你一起換個方向。

<img align="left" src="docs/quote-rule.svg" width="4" height="48" alt="">

Automation should bring people back into their lives, not pull them away.<br>
自動化的目的是讓人回到生活中，而不是脫離生活。

## Current Maturity｜目前開發狀態

**Windows desktop prototype · Not yet available for download**  
**Windows 桌面原型 · 尚未開放下載**

| Milestone · 里程碑 | What we've tested · 實際進度 |
| --- | --- |
| Desktop · 桌面介面 | View messages and local previews beside the chat or in a separate window.<br>可在聊天室旁或獨立視窗查看訊息與本機預覽。 |
| Local inference · 本地推理 | The desktop backend generated and delivered replies in isolated tests.<br>已使用隔離資料，驗證桌面後端能執行本地推理並交付回覆正文。 |
| Memory · 記憶整合 | In isolated desktop tests, a local model received a relevant memory alongside the current request. We verified that the reply was saved and could be read back.<br>桌面隔離測試中，本地模型已能同時收到當前請求與相關回憶。生成的回覆也能在聊天室保存並讀回。 |
| [Post-quantum handshake · 後量子握手](docs/YOUR_DATA_YOUR_CHOICE.md#hybrid-handshake) | In an isolated test, two endpoints established a hybrid post-quantum connection and rejected a classical-only fallback. Testing on phones is still ahead.<br>隔離測試已驗證混合式後量子握手成功，也確認對端只支援傳統金鑰交換時，連線會中止。手機實測尚待進行。 |

**[Picking Up Where We Left Off](docs/PRODUCT_PROGRESS.en.md#task-continuity) · [接著上次的進度做下去](docs/PRODUCT_PROGRESS.zh-TW.md#task-continuity)**

In an isolated test, ITHERLA resumed a local task twice without another message from the user. Automatic scheduling is still in development.<br>
隔離測試中，伊瑟拉兩次整理注意力視窗後，都能接著做下一段，不需要使用者再說「繼續」。正式自動排程仍在開發中。

[2026-12-20 · Development checkpoint and hashes｜開發節點與雜湊](evidence/2026-12-20_c2a93ba09d9c.md)

## Documentation｜文件索引

- **Architecture · 系統架構**　[Technical concepts](docs/TECHNICAL_CONCEPTS.en.md) · [技術概念](docs/TECHNICAL_CONCEPTS.zh-TW.md)
- **Learning · 學習方式**　[Bidirectional feedback and continuous improvement｜雙向回饋與持續改進](docs/BIDIRECTIONAL_FEEDBACK.md)
- **Development · 開發狀態**　[Product vision and milestones](docs/PRODUCT_PROGRESS.en.md) · [產品願景與開發進度](docs/PRODUCT_PROGRESS.zh-TW.md)
- **Evidence · 開發證據**　[All checkpoints and hashes｜歷次開發節點與雜湊](evidence/)

### Design Questions｜設計問題

*Technical notes · Updated 2026-12-21 · 雙語技術專題*

These notes use everyday scenarios to explain design choices, what we've tested and what remains open. The scenarios are illustrations, not product demos.

從日常情境出發，對照公開研究或業界指引，說明設計取捨、已測範圍與待驗問題。文中情境為示例，並非產品實測展示。

1. [When should a memory stay quiet?｜什麼時候，記得也不必提起？](docs/RELEVANT_MEMORY.md)
2. [When an AI starts agreeing with itself｜當 AI 開始附和過去的自己](docs/INDEPENDENT_JUDGMENT.md)
3. [Can you change your mind without starting over?｜改變心意，需要從頭來過嗎？](docs/CHANGING_PREFERENCES.md)
4. [Learning a skill is not permission to use it｜學會一件事，不等於獲准去做](docs/CAPABILITY_AND_PERMISSION.md)
5. [Fewer approval prompts, more control｜少一點確認，多一點掌控](docs/INTERRUPTIBLE_WORK.md)
6. [Did it actually happen?｜它真的做完了嗎？](docs/VERIFIABLE_ACTIONS.md)
7. [Your Data, Your Choice.｜你的資料，由你決定。](docs/YOUR_DATA_YOUR_CHOICE.md)
8. [Can an Agent remember without having to stay awake?｜Agent 能否不必永遠保持清醒，依然記得過去？](docs/SHUTDOWN_AND_RECOVERY.md) · [Backups and self-replication｜備份與自我複製](docs/SHUTDOWN_AND_RECOVERY.md#backup-and-replication)
9. [One answer, more than one way to think｜同一個答案，不只一種思路](docs/COGNITIVE_DIVERSITY.md)
10. [Can you switch models without changing the rules?｜換了模型，安全邊界也會跟著變嗎？](docs/MODEL_CHOICE_AND_SAFEGUARDS.md)
11. [An open standard for AI safety verification｜AI 安全倡議：讓每個人都能驗證安全承諾](docs/VERIFIABLE_SAFETY.md)
12. [What if the AI trying to save the world lost its guardrails?｜如果想拯救世界的 AI 被拆掉了安全護欄呢？](docs/WHEN_GUARDRAILS_ARE_REMOVED.md)

<img align="left" src="docs/quote-rule.svg" width="4" height="64" alt="">

References to third-party research and publications are provided for informational and analytical purposes only. They do not imply endorsement, affiliation, or certification.

本系列引用第三方研究與公開出版物，僅供資訊參考及技術分析，不代表相關作者或機構對 ITHERLA 的背書或認證，也不表示雙方有合作關係。

## Product Direction｜產品方向

**1. What stays when you switch models?**

We're designing the Agent's identity and memory to live outside any one model. You should be able to continue in the same chat across local, cloud and hybrid setups without changing which conversations you can access.

**換模型時，什麼會留下來？**

我們把 Agent 的身分和記憶放在模型之外。設計目標是讓你在本地、雲端與混合模式間切換時，仍能和同一位 Agent 在原聊天室繼續協作，原有聊天室的存取範圍也不因此改變。

**2. How can a companion remember without getting stuck in the past?**

A past preference can help explain a choice. It should also be open to correction when the situation changes.

**怎麼記得過去，又不被過去綁住？**

過去的偏好能幫助 Agent 理解你當時的選擇。情境變了，它也要能根據現在的線索重新判斷。

**3. Can we get better at working together?**

A useful way of working can become a reusable skill. Your feedback and real outcomes should help the Agent recognize when that approach fits and when to try something else.

**一起做過的事，能讓下次合作更順手嗎？**

好用的方法可以整理成技能。你的回饋和實際結果，能幫助 Agent 辨認什麼時候適合沿用，什麼時候該換個做法。

**4. Does knowing you better mean more permission to act?**

No. Understanding that you want feedback on a draft doesn't grant permission to publish it. Work within a valid authorization can continue without asking you to approve every step.

**越了解你，就能替你做更多決定嗎？**

不會。知道你想聽聽對初稿的意見，不等於可以替你投稿。在有效授權範圍內、必要條件仍成立時，也不必做一步就問一次。

**5. When should an Agent step back?**

If you're learning, a hint might be more useful than a finished answer. If you're playing together, you might want the controls back for your favorite part. Game control is not enabled. Future testing depends on verified capabilities, your permission, and the rules of each game and platform.

**什麼時候該把空間留給你？**

學習時，你可能只需要一個提示，想自己解出答案。一起玩遊戲時，遇到最喜歡的橋段，你可能想親手操作。遊戲控制目前未開放，未來測試須通過能力驗證、取得使用者授權，並符合遊戲與平台規則。

<img align="left" src="docs/quote-rule.svg" width="4" height="48" alt="">

**Intelligence is about choosing well, not reacting fast.**<br>
**智慧不是反應力，是選擇力。**

## Partnerships and Sponsorship｜合作與贊助聯繫

For development sponsorship, strategic partnerships, research collaboration, or early product discussions, contact [itherla.project@gmail.com](mailto:itherla.project@gmail.com).

Please include a brief overview in your first email and leave out confidential information. If we need to exchange confidential material, we can first agree on how to share and protect it.

開發贊助、策略合作、研究交流或早期產品合作洽詢，請聯絡 [itherla.project@gmail.com](mailto:itherla.project@gmail.com)。

初次來信簡單說明來意即可，請勿附上機密資料。如需交換機密資料，可先約定傳送方式與保密條件。

## Evidence Method｜開發證據如何留存

Checkpoint records publish Git commit and tree identifiers. Where separately archived, Git bundles, tracked-source snapshots, validation output, and SHA-256 manifests remain private and are not uploaded to this ledger.

These records support development continuity and later comparison. They do not independently prove authorship, originality, legal compliance, product safety, commercial readiness, or an immutable trusted timestamp.

節點紀錄公開 Git 提交與檔案樹識別碼。另行封存的 Git 備份、原始碼快照、驗證輸出與 SHA-256 清單均為私人資料，不上傳到本證據庫。

這些紀錄便於延續開發與日後比對，不能單獨證明作者身分、原創性、法規遵循、產品安全、商用就緒程度，也不等於不可篡改的可信時間戳。

## Repository Boundaries｜公開範圍與使用限制

- [Copyright, brand, and use notice](COPYRIGHT_AND_USE.md)
- [Contribution policy](CONTRIBUTING.md)
- [Security reporting scope](SECURITY.md)
- [Public-release readiness record](PUBLICATION_READINESS.md)

This repository shares ITHERLA's product direction, technical concepts, and development records. It does not provide source code or unpublished implementation details. Unless a file states otherwise, the published material is not open source and all rights are reserved. For commercial use of the ITHERLA name, logo, or visual assets, please [contact us](mailto:itherla.project@gmail.com) first.

This repository is a limited public record, not the product distribution channel. It accepts no source-code, model, dataset, prompt, architecture, or executable contributions at this stage.

- [著作權、品牌與使用說明](COPYRIGHT_AND_USE.md)
- [貢獻政策](CONTRIBUTING.md)
- [資安通報範圍](SECURITY.md)
- [公開發行準備紀錄](PUBLICATION_READINESS.md)

本庫公開的是 ITHERLA 的產品方向、技術概念與開發紀錄，不提供原始碼或未公開實作。除非個別檔案另有說明，公開內容並未採用開源授權，並保留所有權利。若想將 ITHERLA 的名稱、標誌或視覺素材用於商業用途，請先[聯繫我們](mailto:itherla.project@gmail.com)。

這裡是有限範圍的公開紀錄，不是產品下載管道。現階段不接受原始碼、模型、資料集、提示詞、架構或可執行檔的投稿。
