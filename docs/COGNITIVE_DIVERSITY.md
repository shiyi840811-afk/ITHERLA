[ITHERLA](../README.md) · [Design Questions｜設計問題](../README.md#design-questions設計問題) · 2026-12-16

# One answer, more than one way to think
## 同一個答案，不只一種思路

*Preserving cognitive diversity in human–AI collaboration｜在人與 AI 的協作中保留認知多樣性*

“I know the answer is 55. I want to know why my drawing works.”

「我知道答案是 55。我想知道的是，為什麼我這樣畫也算得出來？」

Imagine two people adding the numbers from 1 to 10. One pairs 1 with 10, 2 with 9, and so on. The other draws a staircase of dots, starting with one dot and adding one more in each row. An Agent that always teaches pairing can get every answer right and still miss the second person's question.

假設兩個人都在算 1 加到 10。一個人把 1 和 10、2 和 9 依序配對。另一個人畫了一座點點階梯，第一排一個點，往下每排多一個。假如 Agent 每次都教人首尾配對，它可以次次答對，卻始終沒聽懂第二個人想問什麼。

## What gets lost when everyone gets the same hint?｜如果每個人都得到同一個提示，會失去什麼？

In a [World Science Festival conversation](https://www.worldsciencefestival.com/programs/is-the-human-mind-ceding-center-stage/), Terence Tao and Brian Greene considered what mathematics might lose if AI steers different thinkers in similar directions. In [his own writing](https://terrytao.wordpress.com/2026/11/01/mathematics-has-changed-lets-act-like-it/), Tao also describes the value of choosing a worthwhile problem, understanding an AI-generated proof and finding new questions in it.

陶哲軒與 Brian Greene 在[世界科學節的對談](https://www.worldsciencefestival.com/programs/is-the-human-mind-ceding-center-stage/)中，討論了當 AI 把思考方式不同的人引向相似方向時，數學研究可能失去什麼。陶哲軒也在[自己的文章](https://terrytao.wordpress.com/2026/11/01/mathematics-has-changed-lets-act-like-it/)中談到，選出值得研究的問題、理解 AI 產生的證明，再從中提出新問題，本身就有價值。

For ITHERLA, the design question is what happens **before the Agent offers its favorite method**. Can it recognize the idea a person is already developing and help them take it further?

對伊瑟拉來說，設計上的關鍵在於：**Agent 提出自己最熟悉的方法之前，能不能先看懂眼前這個人正在發展的想法，陪他再往前走一步？**

## Keep the person's idea in play｜讓使用者的思路走下去

In our example, the Agent might ask, “What if you drew a second staircase, turned it upside down and fitted the two together?” The person notices a rectangle: ten rows of eleven dots. Half of that is 55. Then they point out something the Agent hadn't mentioned: “So each row is one of those pairs?”

回到階梯的例子，Agent 可以問：「如果再畫一座一樣的階梯，倒過來拼上去呢？」使用者看見了一個長方形：十排，每排十一個點，取一半就是 55。接著，他發現了 Agent 還沒說的事：「所以每一排，剛好就是剛才的首尾配對？」

That connection came from the person. A useful record of the exchange would keep the drawing method, the connection they noticed and the question they wanted to explore. Saving only “55” loses all three. Saving “always use pictures” turns one discovery into a restriction.

這個連結是使用者自己發現的。值得留下的，有他怎麼畫、他看出了什麼關聯，還有他原本想弄懂的問題。只記住「55」，三者都會消失。記成「以後一律用圖解」，又把一次發現變成了限制。

## What should carry forward?｜下一次，什麼值得帶回來？

Agents can share a model while drawing on different experiences. ITHERLA is designed to keep track of whose idea it was, where it applied and what later changed. A person can correct the Agent, the Agent can offer a different explanation, and a result can challenge both. [Feedback goes both ways](BIDIRECTIONAL_FEEDBACK.md).

即使用同一個模型，不同 Agent 也可以參考各自的經驗。伊瑟拉的設計希望保留想法來自誰、在什麼情況下適用，以及後來有什麼改變。人可以修正 Agent，Agent 也可以提出另一種解釋，實際結果則可能推翻雙方的看法。這就是我們所說的[雙向回饋](BIDIRECTIONAL_FEEDBACK.md)。

Sometimes the person simply wants the sum. Then “55” is enough. Preserving the opportunity to explore shouldn't turn every question into a lesson or every agreement into a debate.

有時候，使用者就只是想知道總和。那麼，回答「55」就夠了。保留探索的機會，不必把每個問題都變成一堂課，也不必把每次認同都變成辯論。

## What we have tested and what remains open｜已測範圍與待驗問題

In isolated tests, we checked that earlier agreement can remain context without becoming fresh evidence or a new instruction. We also checked that revisiting the same material allows a new assessment without counting the original stimulus again. The staircase story is a design example, not a product demonstration.

隔離測試已檢查：先前的共識可以保留為脈絡，不會因此成為新證據或新指令；重讀同一份資料時，可以重新評估，也不會把原始刺激重複計入。階梯故事是設計示例，並非產品實測。

These checks cannot tell us whether people using the same model will retain distinct approaches over months of collaboration. One question for future testing is whether someone can return to an unfinished idea, see what changed their mind and still choose a different approach. How to show that history without interrupting the conversation remains an open interface question.

這些檢查還不能證明，使用同一模型的人在長期協作後，依然能保有不同的思路。未來我們想驗證的是：一個人能否接續尚未完成的想法，看懂當初為何改變看法，也仍然能選擇另一條路。介面要怎麼呈現這段歷程，又不打斷對話，仍待設計。

**The purpose of AI is not to make everyone think alike, but to expand the ways we can think.**

**AI 的目的不是讓所有人以相同的方式思考，而是拓展我們思考的可能性。**
