[ITHERLA](../README.md) · [Design Questions｜設計問題](../README.md#design-questions設計問題) · 2026-12-13

# Your Data, Your Choice.｜你的資料，由你決定。

**We want you to stay because you love the experience, not because your memories are locked inside it.**

**我們希望你留下來，是因為喜歡這段體驗，而不是因為記憶被鎖在這裡。**

Imagine finishing the story about the key on the table. By now, your Agent knows when you want a hint and when you want to write alone. You'd like a second opinion on the last paragraph. How much of that history should go with the question?

還記得首頁那把留在桌上的鑰匙嗎？寫到故事尾聲，Agent 已經慢慢摸清楚，什麼時候你想聽一點提示，什麼時候你想自己寫。現在，你只想找另一個模型看看最後一段。為了問這個問題，需要把多少過去的對話一起交出去？

**Development note · 2026-12-13**<br>
The following describes our design. Selected backup and recovery paths have passed isolated tests. The full desktop experience and transfer to other products remain unverified.

**開發註記 · 2026-12-13**<br>
以下說明設計方向。部分備份與復原流程已通過隔離測試，完整桌面操作與跨產品遷移仍待驗證。

## 1. Start on your device｜從你的裝置開始

We design for everyday conversations to run locally by default. Asking for help with a sentence shouldn't require sending your journal, earlier drafts or other conversations to a cloud service.

我們以本機處理日常對話為預設。只想改一句話時，不該為此把寫作日記、歷次草稿或其他聊天室的內容一併交給雲端服務。

## 2. Keep the draft separate from the lesson｜把原稿和學到的經驗分開

“Leave the ending open” belongs in the conversation record. Your Agent might remember that choice for this story. A technique for writing ambiguous endings could become a reusable skill. You can still ask for a clear resolution in your next story.

「結局留白」這句原話保存在聊天紀錄裡。Agent 可以記住你對這篇小說的選擇，也可以把寫開放式結局的方法整理成技能。到了下一篇，你仍然可以想寫一個明確的結局。

The manuscript itself is a separate file. A memory of discussing it is no substitute for a backup of the original.

小說原稿則是另一份檔案。Agent 記得你們討論過什麼，不代表原稿已經備份。

## 3. Decide what leaves your device｜決定哪些內容可以離開本機

For a cloud review, the goal is to send only the relevant excerpt to a provider you've authorized. If names don't matter, they can be removed. If a sensitive detail is essential and your permission doesn't cover sharing it, the Agent should explain why and ask before sending it. Routine work within an existing grant can continue without repeated prompts.

請雲端模型協助看稿時，目標是只把相關段落交給你已授權的服務商。人名無關緊要，就先隱去。若某個敏感細節確實影響判斷，而原有授權未涵蓋這次傳送，Agent 應先說明原因，問過你再送出。原有授權已涵蓋的日常工作，則不必每段都重新確認。

## 4. Make recovery possible｜換了設備，也要有路可回

In isolated tests, we restored sample data with an encrypted backup and its passphrase, without the original device or phone. A local backup and an upload to cloud storage are separate choices. We're designing a preview that shows what will be included, what will be left out and where the backup will go.

在隔離測試中，我們用加密備份和復原密語還原了測試資料，過程不需要原裝置或原手機。備份到另一顆硬碟，跟上傳到雲端空間，是兩個不同的決定。我們規劃讓你在備份前先看清楚：會存什麼、排除什麼，以及存到哪裡。

<a id="hybrid-handshake"></a>

### Protecting the approval channel｜保護手機確認操作時的連線

Imagine using your phone to approve a sensitive data transfer from your computer. What if the two devices can't establish the level of protection you expect? Our design pauses that transfer rather than silently switching to a weaker connection. You can keep working on your draft.

假設你正用手機確認一筆從電腦送出敏感資料的操作。如果兩台裝置無法建立符合要求的安全連線，怎麼辦？我們的設計是暫停這筆傳送，不在你不知情的情況下降低保護等級。你仍然可以繼續寫稿。

**What we tested · 2026-12-13**<br>
In an isolated Windows test, both endpoints agreed on a shared key using a combination of classical and post-quantum methods. When one endpoint supported only the classical method, the handshake failed as intended.

**驗證進度 · 2026-12-13**<br>
在 Windows 隔離測試中，連線雙方結合傳統與後量子兩種方法，成功建立共用金鑰。當其中一端只支援傳統方法時，系統如預期拒絕建立連線。

This test covered key exchange only. Pairing and identity checks on real phones are still pending. The result does not establish post-quantum protection for approval signatures or stored backups.

這次只驗證連線時的金鑰交換。手機實機配對與雙方身分核對仍待驗證，這項結果也不代表操作批准的數位簽章或儲存的備份檔已具備後量子保護。

## 5. Know what you can take with you｜離開時，知道能帶走什麼

We plan to open-source the transfer format and reference tools after validation, so other developers can build compatible importers. What a destination can use will depend on what it supports.

我們規劃在驗收後公開遷移格式，並開源參考工具，讓其他開發者也能製作相容的匯入功能。到了新系統，哪些內容能直接使用，仍取決於對方支援的格式與功能。

| Example · 例子 | Intended treatment · 預計如何處理 |
|---|---|
| Personal memories and skills · 個人記憶與技能 | Include selected material you have the right to transfer. 可選擇帶走有權遷移的內容。 |
| Media you manage yourself · 自行管理的影音 | Keep a reference where appropriate. Back up the originals separately. 視情況保留參照，原檔需另外備份。 |
| Tool connections · 工具連線 | Carry eligible non-secret settings. Reconnect at the destination. 可帶走符合條件的非機密設定，到新環境再連線。 |
| Credentials and active permissions · 登入憑證與生效中的操作授權 | Exclude them. Restoring a memory does not restore permission to act. 不隨包移轉。還原記憶不會一併恢復操作權。 |

## 6. Change models without starting over｜換模型，不必從頭認識

We keep Agent identity and memory separate from the model doing the reasoning. Our goal is for you to reopen the same chat and ask, “Where did we leave the key?” A different model may suggest a different ending. The decision to leave it open is still yours.

我們把 Agent 的身分與記憶和負責推理的模型分開。希望換了模型，你仍能在原本的聊天室接著問：「上次那把鑰匙，我們放在哪裡了？」新模型或許會提出不同的結局，但要不要留下那份懸念，還是由你決定。

---

[Next: Can an Agent remember without having to stay awake?｜Agent 能否不必永遠保持清醒，依然記得過去？](SHUTDOWN_AND_RECOVERY.md)

[Back to ITHERLA｜回到首頁](../README.md) · [Progress](PRODUCT_PROGRESS.en.md) · [開發進度](PRODUCT_PROGRESS.zh-TW.md)
