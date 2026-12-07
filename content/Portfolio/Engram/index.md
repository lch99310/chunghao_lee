+++
date = '2026-12-01T00:00:00+11:00'
title = "Engram (My AI Memory System): From Pasting Context to Not Repeating Mistakes, and How I Designed It"
tags = ['Product Design', 'AI', 'PM', '中文']
thumbnail = 'pic.png'
+++

## 從貼上下文到不再一錯再錯：我怎麼設計 AI 記憶系統 Engram

<figure style="margin: 2em 0;">
  <img src="pic.png" alt="Engram version 3: four checkpoints along the work, like stations on a production line; a second AI reviews each answer, scripted checks run before saving, a weekly review tidies up, and a repeated mistake moves its lesson up one station" style="width: 100%; display: block; border-radius: 8px;">
  <figcaption style="margin-top: .6em; font-size: .82em; line-height: 1.55; opacity: .7; text-align: left;">
    Engram today: a checkpoint at each step where a mistake can happen, and a lesson that moves up when the mistake comes back.<br>
    現在的 Engram：在每一個可能出錯的步驟設一道檢查站，同一個錯再犯，那條教訓就升一站。
  </figcaption>
</figure>

I asked an AI to help me weigh a choice. It made a quick call at the start. A few turns later it read the original document, found it had been wrong, and said so.

我請 AI 幫我評估一個選擇。一開始，它很快下了判斷。聊了幾輪之後，它去讀了原始文件，發現自己弄錯了，也老實改了口。

But in the end, when it wrote the summary for me, the summary still carried the call it had taken back.

可是到最後，它幫我寫總結時，寫進去的還是一開始那個已經被推翻的判斷。

It had not forgotten anything. It remembered too much: the old and the new sat side by side, and it could not tell which one was the latest.

它不是忘了。它是記得太多：新的和舊的放在一起，它分不出哪一個才是最新的。

It is a small thing, but it holds almost every problem I worked on over the past few months. I built a memory for my AI and called it Engram. Between July and November 2026 it went through three versions. This piece records, for each one, the problem it set out to solve, how it was designed, whether it worked, and what it left behind.

這是一件小事，卻幾乎是過去幾個月我在處理的所有問題的縮影。我替自己的 AI 設計了一套記憶，叫 Engram。從 2026 年 7 月到 11 月，它改了三版。這篇文章記錄每一版要解決什麼問題、怎麼設計、解決了沒有，又留下了什麼。

## Why I Built It // 為什麼要做

I use AI every day: to research, sort out my thinking, make decisions and write. Over time one thing wore on me. Every new conversation started with an AI that did not know me. I had to paste the background in again: what I was working on, what I cared about, where we had left off. In [*AIdentity*](/portfolio/aidentity/) I called this the description tax.

我每天都在用 AI：查資料、整理想法、做決定、寫文章。用久了，有一件事越來越煩：每開一個新對話，AI 都不認識我。我得把背景重新貼一次：我在做什麼、在意什麼、上次談到哪裡。在〈[AIdentity](/portfolio/aidentity/)〉裡，我把這筆成本叫做「描述稅」。

In April 2026, Andrej Karpathy shared an idea he called the LLM Wiki. Instead of pasting material into every chat, keep it as a set of linked notes and let the AI find and maintain what it needs. I built my first version on that idea (written up in [*My LLM Wiki*](/portfolio/my-llm-wiki/)).

2026 年 4 月，Andrej Karpathy 分享了一個叫 LLM Wiki 的構想：與其每次把資料貼給 AI，不如把資料整理成一份互相連結的筆記，讓 AI 自己去找、自己去維護。我照著這個想法，做了第一版（記錄在〈[My LLM Wiki](/portfolio/my-llm-wiki/)〉）。

It worked. I stopped pasting background, and the AI went looking through the notes on its own. It came to know me better, and its answers became more to the point.

效果很明顯。我不用再貼背景，AI 會自己去翻相關的筆記。它對我越來越了解，回答也越來越有針對性。

After a few months of use, though, new problems kept appearing. Every later version of Engram was forced by the problems of the one before it.

但用了幾個月，新的問題一個接一個冒出來。Engram 後來的每一版，都是被上一版的問題逼出來的。

## Requirements // 需求

I did not start with these five requirements. They came out of problems I hit across the three versions. They are listed first as a map for the rest of the piece.

這五條需求，不是一開始就想好的，而是三個版本一路撞出來的。先放在前面，當作整篇的地圖。

| Requirement · 需求 | Why it matters · 為什麼重要 |
|---|---|
| 1. One set of rules for every AI<br>一份規則，所有 AI 都適用 | I use AI from several companies. Changing tools should not mean changing memory.<br>我同時用好幾家的 AI。換工具，不該換記憶。 |
| 2. Remember past mistakes and stated preferences, and do not repeat them<br>犯過的錯、說過的偏好要記住，而且不再犯 | Correcting the same mistake a second time costs more than the first.<br>同一個錯糾正第二次，比第一次更累。 |
| 3. Easy to maintain<br>好維護 | Nothing should depend on someone remembering to do it, an AI included.<br>不能靠任何人記得去做某件事，AI 也一樣。 |
| 4. Originals can be found again, and related past analysis is actually used<br>原始資料找得回來，相關的舊分析真的被用上 | A conclusion that cannot be traced to its source cannot be checked again.<br>一句結論如果追不回出處，就沒辦法再檢查。 |
| 5. When two sources disagree, keep both and keep both traceable<br>兩份資料說法不一樣時，兩邊都留下、都追得到 | Not knowing who is right today does not mean we never will.<br>今天看不出誰對，不代表以後看不出來。 |

## Three Versions // 三個版本

<figure style="margin: 2em 0;">
  <a href="fig0-relay.png"><img src="fig0-relay.png" alt="Three columns, one per version: the problem it set out to solve, how it was designed, and the problem it left behind, which becomes the next version's problem" style="width: 100%; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: .6em; font-size: .82em; line-height: 1.55; opacity: .7; text-align: left;">
    Each version was forced by the one before it: the problem one version leaves behind is the problem the next one has to solve.<br>
    每一版都是被上一版逼出來的：上一版留下的問題，就是下一版要解的題目。
  </figcaption>
</figure>

### Version 1: The Filing Cabinet (July 2026) // 第一版：檔案櫃（2026 年 7 月）

**The problem:** pasting the background into every conversation.

**要解決的問題：** 每次對話都要重貼一次背景。

**The design:** everything goes into an inbox first. The AI then sorts it into three layers: the original, never edited; a text copy the AI can read, which points back to the original; and analysis pages, where every line names its source. One set of rules tells every AI how to use this memory.

**怎麼設計：** 所有資料先丟進一個收件匣，再由 AI 整理成三層：原件，一個字都不改；文字版，讓 AI 讀得懂，並且指回原件；分析頁，每一句都標出處。另外有一份規則，告訴每一個 AI 該怎麼使用這套記憶。

<figure style="margin: 2em 0;">
  <a href="fig1-v1.png"><img src="fig1-v1.png" alt="Version 1 flowchart: material is filed into originals, a readable text copy and analysis pages; when asked, the AI searches by itself, but picks an overwritten July preference instead of the August one" style="width: 100%; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: .6em; font-size: .82em; line-height: 1.55; opacity: .7; text-align: left;">
    Version 1: the AI finds things by itself, but cannot tell an old update from the latest one.<br>
    第一版：AI 會自己去找，卻分不出哪個是之前的更新、哪個是最新的更新。
  </figcaption>
</figure>

**Did it work?** Yes. The AI looked things up itself, and I no longer had to paste anything.

**解決了嗎：** 解決了。AI 會自己去找，不用我再貼。

**What it left behind:** the AI could not tell an earlier update from the latest one. I changed a preference, and the correction went onto only one page. The original record was still there and still read as if it applied. For the next two months, that overwritten preference was still pulled back into answers from time to time. The wrong summary at the start of this piece is the same problem.

**留下的問題：** AI 分不出哪些是之前的更新、哪些是最新的更新。我改過一個偏好，修正只寫在其中一頁；原來那份紀錄還在，讀起來就像仍然有效。結果在之後的兩個月裡，這個早就被覆蓋掉的偏好，還不時被 AI 翻出來用。開頭那個總結寫錯的故事，也是同一件事。

So the question for version 2 was: **how do I make sure the AI always gets the latest version first?**

所以第二版要回答的問題是：**怎麼讓 AI 每次都先拿到最新的版本？**

### Version 2: A Note on the Door (Early November 2026) // 第二版：門上的便條（2026 年 11 月初）

**The problem:** give the AI the latest version first, every time.

**要解決的問題：** 讓 AI 每次都先拿到最新的版本。

**The design:**

**怎麼設計：**

- **One "latest status" page.** My goals, timeline, the options I am still weighing, and which claims have been replaced. The AI reads this page at the start of every conversation. It takes precedence; everything older comes after it.
- **一頁「最新狀態」。** 我的目標、時程、還在考慮的選項，以及哪些說法已經被取代。每次對話一開始，AI 先讀這一頁；以它為準，舊資料都排在後面。

- **Replaced claims in one place.** Late in version 1 I had started marking old claims as replaced, but only on one page. Version 2 gathered all of them onto the latest-status page, each with its date and reason.
- **被取代的說法集中列出來。** 第一版後期，我已經開始在舊的說法旁標上「已被取代」，但只標在其中一頁。第二版把它們全部集中到最新狀態這一頁，連日期和理由一起寫清楚。

- **Automatic checks before saving**, on format and sources.
- **每次存檔前，用程式自動檢查**格式和出處。

**Did it work?** Yes. The mistake of pulling up an old update happened only once more, and it was fixed the same day.

**解決了嗎：** 解決了。把舊更新翻出來的錯，之後只再出現一次，而且當天就修好。

**What it left behind:** version 2 could only add. Nothing tidied up. Each time the AI made a mistake, I wrote one more rule. Each time my situation changed, the latest-status page gained a line. Together, the rules and the status page came to 47 KB of text read at the start of every conversation, close to seven thousand English words, and still growing.

**留下的問題：** 第二版只會往上加，沒有一套整理的機制。AI 犯一次錯，我就多寫一條規則；我的狀況變一次，最新狀態那一頁就多一行。規則和最新狀態加起來，每次對話開頭都要先讀 47 KB 的文字，將近七千個英文單字，而且還在變長。

The longer the rules, the harder they were to follow. The same mistakes came back, so I wrote another rule. In *AIdentity* I wrote about the description tax; this is a second one, which I call the correction tax: correcting the same kind of mistake a second and a third time. Under version 2 it only grew. In a single week the same kind of mistake happened four times, and I caught every one myself.

規則越長，越難照做。同樣的錯照樣再犯，我只好再寫一條。在〈AIdentity〉裡我談過描述稅；這裡是另一筆稅，我叫它「糾正稅」：同一類錯，要糾正第二次、第三次。在第二版，這筆稅只會越滾越大。短短一週內，同一類錯出了四次，四次都是我自己抓到的。

<figure style="margin: 2em 0;">
  <a href="fig2-v2.png"><img src="fig2-v2.png" alt="Version 2 flowchart: a latest-status page is read first; below it, a loop in which each mistake adds a rule, the rules grow longer, become harder to follow, and lead to the next mistake" style="width: 100%; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: .6em; font-size: .82em; line-height: 1.55; opacity: .7; text-align: left;">
    Version 2: the latest status is read first, but nothing is ever tidied up. Every mistake adds one more rule, and the pile keeps growing.<br>
    第二版：最新狀態先讀，但沒有整理的機制。每錯一次就多疊一條規則，越疊越高。
  </figcaption>
</figure>

To find out where the mistakes really came from, I laid out all 17 recorded up to version 2. This time I did not ask what the AI got wrong, but at which step it went wrong.

為了弄清楚錯到底出在哪，我把到第二版為止記錄下來的 17 次錯誤攤開來看。這次不看它錯了什麼，而是看它錯在哪一步。

<figure style="margin: 2em 0;">
  <a href="fig3-where.png"><img src="fig3-where.png" alt="Chart of 17 recorded mistakes by step: 11 at the answer step, which version 2 did not check, and 6 at the start of a conversation or when saving" style="width: 100%; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: .6em; font-size: .82em; line-height: 1.55; opacity: .7; text-align: left;">
    Where 17 recorded mistakes happened. Eleven were at the answer step, the one step version 2 did not check.<br>
    記錄下來的 17 次錯誤，各出在哪一步。11 次在回答這一步，而第二版正好在這一步沒有任何關卡。
  </figcaption>
</figure>

The answer was clear. Six happened at the start of a conversation, when the AI read an outdated state, or when saving, when something was left out; version 2 already had some checks at both steps. The other 11 all happened at the answer step. The AI had read the right material, then made the wrong call, or read something and never used it. Version 2 had no check at all at that step.

結果很清楚。有 6 次出在對話開頭讀錯狀態，或存檔時漏了東西，這兩步第二版已經有一些檢查。剩下的 11 次，全都出在「回答」這一步：該讀的都讀對了，卻在回答時判斷錯，或者讀到了、沒用上。而第二版在這一步，一道關卡都沒有。

So the question for version 3 was: **stop stacking up rules, catch each mistake at the step where it happens, and tidy up on a schedule.**

所以第三版要回答的問題是：**不再往上疊規則，而是在錯誤發生的那一步把它攔下來，並且定期整理。**

### Version 3: Checkpoints (Late November 2026) // 第三版：檢查站（2026 年 11 月底）

**The problem:** stop stacking up rules; catch mistakes at the step where they happen, and tidy up regularly.

**要解決的問題：** 不再往上疊規則，而是在錯誤發生的那一步攔下來，並且定期整理。

Anyone who has worked on a production line knows that quality does not come from one full inspection before shipping. Every station has its own check. A defect is caught at the station where it is made, and when the same defect comes back, the inspection steps up. Version 3 borrows that idea.

在產線待過的人都知道，品質不是靠出貨前最後一次全檢。每一個工站都有自己的檢查點：缺陷在哪一站產生，就在哪一站攔下；同一種缺陷再出現，檢驗就升一級。第三版用的就是這套思路。

**The design:**

**怎麼設計：**

- **Four checkpoints:** the start of a conversation, before answering, before saving, and a weekly review.
- **四個檢查站：** 對話開頭、回答之前、存檔之前、每週整理。

- **Every lesson names the checkpoint that stops it.**
- **每一條教訓，都寫明由哪一站攔下。**

- **A repeat moves it up.** When a mistake happens again, its lesson moves one station further: from being read at the start, to review before answering, to automatic checks, and finally to the weekly review.
- **再犯就升一站。** 同一個錯再犯一次，那條教訓就往後移一站：從「開頭讀到」升到「回答前審查」，再到「程式自動檢查」，最後是「每週整理」。

- **The writer and the reviewer are separate.** Before an answer goes out, a second AI that has not seen the conversation checks the draft line by line against the lessons for that kind of question. If it fails, it is revised before it is sent.
- **寫的和審的分開。** 回答之前，另一個沒看過這段對話的 AI，拿著這一類問題的教訓清單逐條審稿。沒過就改，改完才送出。

- **Limits, and retirement.** The rules read at every start stay under 24 KB, about half of what they were. Past the limit, detail moves to a page read only when needed, or a lesson that a script now enforces retires. Every lesson has a review date; once a new model no longer makes that mistake, the lesson retires. The latest-status page has a limit too, and its history lives on a separate page.
- **有上限，也會退場。** 開頭必讀的規則壓在 24 KB 以內，大約是原來的一半；超過上限，就得把細節搬到需要時才讀的地方，或者讓已經由程式把關的教訓退場。每條教訓都有複查日期，換了新模型之後已經不會再犯的，就退場。最新狀態那一頁也有上限，歷史搬到另一頁。

- **Only changes that affect me wait for me.** Everything else is completed automatically once it passes the checks.
- **只有改到我的事，才等我確認。** 其他的修改，檢查通過就自動完成。

<figure style="margin: 2em 0;">
  <a href="fig4-v3.png"><img src="fig4-v3.png" alt="Version 3 flowchart: four checkpoints along the work, like stations on a production line; a second AI reviews each answer, scripted checks run before saving, a weekly review tidies up, and a repeated mistake moves its lesson up one station" style="width: 100%; display: block; border-radius: 8px;"></a>
  <figcaption style="margin-top: .6em; font-size: .82em; line-height: 1.55; opacity: .7; text-align: left;">
    Version 3: like quality checks on a production line, each defect is caught at the station where it happens. A defect that comes back is caught one station further up.<br>
    第三版：像產線上的品管，缺陷在哪一站產生，就在哪一站攔下；同一個缺陷再出現，就升一站檢驗。
  </figcaption>
</figure>

**Did it work?** Both problems version 2 left behind now have a design answer. Rules no longer only pile up: they have a limit, they move out, they retire, and a weekly review takes stock. The answer step now has a checkpoint. While I was building the system, the reviewing AI has already caught the writing AI's mistakes several times: claiming a source link was broken when it was not, miscounting the number of changes, and proposing an automatic rule that, tested against dozens of past changes, would never once have applied.

**解決了嗎：** 第二版留下的兩個問題，都有了對應的設計。規則不再只會往上疊：有上限、會搬出、會退場，每週還有一次盤點。回答這一步也有了檢查站。在建這套系統的過程中，審稿的 AI 已經擋下了好幾次 AI 自己的錯：說某個出處的連結斷了，其實沒有；把修改的次數算錯；提出一條自動處理的規則，拿過去幾十次修改去試，一次都用不上。

What is not finished is the weekly review: the method and the code are written, but the schedule is not running yet.

還沒做完的是每週整理：做法和程式都已經寫好，排程還沒開始跑。

## Design Trade-offs // 設計取捨

Every choice gives something up. Three mattered most.

每一個選擇，都意味著放棄另一個。最關鍵的有三個。

**Measure before building, rather than finishing the plan.** Version 3 was planned in three stages. Before the second stage, I measured where things stood: can each analysis be traced to its originals, and can each original be traced to the analysis that used it? Two of the four tasks planned for that stage turned out to be fixing things that already worked, so I dropped them.

**先量再做，而不是照計畫做完。** 第三版原本分三個階段。做第二階段之前，我先量了一次現況：從分析找得到原件嗎？從原件找得到用過它的分析嗎？量完才發現，第二階段原本的四項工作，有兩項是在補早就做到的東西，就砍掉了。

**One more review, at the cost of speed.** Reviewing every answer makes it slower and uses more computing power. So only analysis, recommendations and text meant for other people are reviewed; small talk and lookups are not.

**多一道審查，換慢一點。** 每個回答多審一次，就慢一點，也多花一點運算。所以只有分析、建議和要對外的文字要審，閒聊和查資料不審。

**Only what affects me waits for me; the rest runs on its own.** If every change needed my approval, I would become the bottleneck. If everything ran on its own, I would lose control of my own memory. The decision comes down to one question: does this change touch my positions, the rules themselves, public text, or widen what may be made public? If yes, it waits for me. If not, it completes once the checks pass.

**改到「我」的事才等我，其餘自動處理。** 每一次修改都要我點頭，我就成了瓶頸；全部自動處理，我又會失去對自己記憶的掌控。最後的判斷只剩一題：這個修改有沒有碰到我的立場、規則本身、公開的文字，或是放寬了哪些內容可以公開？有，就等我確認；沒有，檢查通過就自動完成。

## Learning from the Experts // 向專家學習

This design draws on many people's ideas. From each I took one lesson, used it in one of the versions, and adapted it to my own case.

這套設計參考了很多人的想法。每一位，我都學了一件事，用在其中一版，也照自己的情況改過。

- **Andrej Karpathy, "LLM Wiki": let the AI maintain its own notes.** This was where version 1 started. I added the text-copy layer and source numbers, so every line can be traced to its original.
- **Andrej Karpathy〈LLM Wiki〉：讓 AI 自己維護一份筆記。** 這是第一版的起點。我多加了文字版這一層和出處編號，讓每一句都追得回原件。

- **Anthropic, "The components of agent memory": the raw record is the ground truth; the layer read every time should be small; information that changes should be checked again on a schedule.** Version 3's limits and weekly review come from here, and it confirmed version 2's habit of reading the latest status first. One thing I added was keeping the text of my conversations with the AI, as raw material for finding mistakes and preferences.
- **Anthropic〈The components of agent memory〉：原始紀錄才是真相；每次都要讀的那一層要小；會變的資訊要定期回頭檢查。** 第三版的上限和每週整理，都來自這裡；它也印證了第二版「先讀最新狀態」的做法。我多做的一件事，是把我和 AI 的對話文字也存下來，當成找錯誤、找偏好的原料。

- **Anthropic on designing long-running tasks: an AI that grades itself grades high; keep the writer and the reviewer apart.** Version 3's reviewing AI is this idea.
- **Anthropic 談長時間任務的設計：讓 AI 給自己打分，分數會偏高；寫的和審的要分開。** 第三版回答前的審稿 AI，就是這個想法。

- **Claude and LangChain on loops: let the AI do, check, do again, and learn from its failures to change how it works.** I applied the same idea to lessons: one more repeat, one more station.
- **Claude 和 LangChain 談「迴圈」的文章：讓 AI 反覆做、反覆檢查，並且從失敗回頭修正做法。** 我把同樣的想法用在教訓上：再犯一次，就升一站。

- **Engram, the startup of the same name: what a memory holds and how it is used are two different things.** They train how to use memory directly into the model. I cannot do that, so I use the lessons list and a reviewing AI instead.
- **同名的新創公司 Engram：記憶的內容，和怎麼使用記憶，是兩件事。** 它們把「怎麼使用記憶」直接訓練進模型裡。我做不到這一步，所以用教訓清單加上審稿的 AI 來代替。

## Remembering Is Not the Hard Part // 結語：難的不是記得

From pasting context, to an AI that finds things itself. From not telling old from new, to reading the latest status first. From stacking up a rule after every mistake, to catching it at the step where it happens. Each of the three versions was forced by the problem before it.

從每次貼上下文，到 AI 自己去找；從分不清新舊，到先讀最新狀態；從錯了就往上疊，到在錯誤發生的那一步攔下。三個版本，每一步都是被上一個問題逼出來的。

Models will change from one generation to the next; the memory has to stay. *AIdentity* asked who should hold the memory. This piece asks how to make sure the remembering is not wasted.

模型會一代一代地換，記憶要留下來。〈AIdentity〉談的是記憶放在誰手上；這一篇談的是，記憶怎麼樣才不會白記。

Remembering is the database's job. Catching the mistake is memory's job.

記得，是資料庫的工作；攔得住，才是記憶的工作。

---

*Engram in this piece is the set of memory rules I proposed in AIdentity. It is not related to the startup of the same name or to DeepSeek's paper of the same name.*

*本文的 Engram，是我在〈AIdentity〉裡提出的記憶規則，和同名的新創公司、DeepSeek 的同名論文都沒有關係。*

### References // 參考資料
- [Andrej Karpathy, "LLM Wiki" (GitHub gist, April 2026)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [Anthropic, "The components of agent memory" (November 2026)](https://www.anthropic.com/research/components-of-agent-memory)
- [Anthropic, "Harness design for long-running application development" (March 2026)](https://www.anthropic.com/research/harness-design-long-running-apps)
- [Claude, "Loop engineering: Getting started with loops" (June 2026)](https://claude.com/resources/articles/getting-started-with-loops)
- [LangChain, "The Art of Loop Engineering" (June 2026)](https://www.langchain.com/blog/the-art-of-loop-engineering)
- [Engram, "Learning in a world of notes" (November 2026)](https://engram.com/blog/learning-in-a-world-of-notes)

---
*© Chung-Hao Lee. All Rights Reserved.
All content on this webpage—including but not limited to text, images, design, code, and multimedia materials—is protected under the international copyright treaties. Unauthorized reproduction, modification, distribution, public transmission, or commercial use is strictly prohibited. Legal action will be taken against infringement.* <br>
*© 李崇豪。保留所有權利。
本網頁之內容（包括但不限於文字、圖片、設計、程式碼及多媒體素材）均受國際著作權條約保護。未經書面授權，嚴禁任何形式之複製、改作、散布、公開傳輸或商業利用。侵權者將依法追訴。*
