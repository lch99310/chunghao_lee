+++
date = '2026-12-11T00:06:00+00:00'
title = "Everyone Uses AI Now. But Do You Know Who Should Do What, and How?"
tags = ['AI Practice Journal', 'Using AI', 'Sharing', '中文']
thumbnail = 'pic.png'
+++


![](pic.png)

This is the AI era. This series is what I learned from using AI in 2026, in three parts:

<ul style="list-style: none; padding-left: 0; line-height: 1.9;">
  <li style="opacity: .45;"><a href="/posts/ai-and-people-1/">① Everyone Uses AI Now. But Do You Know If It Got It Right?</a></li>
  <li><strong>② Everyone Uses AI Now. But Do You Know Who Should Do What, and How?</strong> (this part)</li>
  <li style="opacity: .45;"><a href="/posts/ai-and-people-3/">③ Everyone Uses AI Now. But Do You Know What to Build?</a></li>
</ul>

現在是 AI 時代。這個系列是我 2026 年使用 AI 的心得，一共三篇：

<ul style="list-style: none; padding-left: 0; line-height: 1.9;">
  <li style="opacity: .45;"><a href="/posts/ai-and-people-1/">① AI 時代，人人都用 AI，但你要知道 AI 做得對不對</a></li>
  <li><strong>② AI 時代，人人都用 AI，但你要知道交給誰、怎麼做</strong>（本篇）</li>
  <li style="opacity: .45;"><a href="/posts/ai-and-people-3/">③ AI 時代，人人都用 AI，但你要知道要做什麼</a></li>
</ul>

This part is about one thing: what using AI well actually means.

這一篇主要想談：會用 AI，到底是會什麼。

[The previous part](/posts/ai-and-people-1/) showed that AI lets anyone walk into a new field fast. So where does the difference between people lie?

[上一篇](/posts/ai-and-people-1/)講到，AI 讓每個人都能很快走進一個新領域。那人跟人之間的差別，在哪裡？

## Two Stories That Never Happened // 兩條不存在的新聞

Every morning a briefing lands on my phone automatically. It's called [My Daily Digest](https://github.com/lch99310/My_Daily_Digest). Each day the code pulls from a dozen-plus news sources and hands them to AI to turn into a few key cards: one on the data-center industry every day, one on frontier AI every week.

我有一個每天早上自動送到手機的簡報，叫 [My Daily Digest](https://github.com/lch99310/My_Daily_Digest)。程式每天去抓十幾個新聞來源，交給 AI 整理成幾張重點卡片：數據中心產業每天一份，AI 前沿每週一份。

One day in October 2026, the data-center briefing carried two stories under the name of a real outlet. Neither story existed. The model had made them up.

2026 年 10 月的某一天，數據中心那份簡報裡出現了兩條新聞，還掛著一家真實媒體的名字。那兩條新聞不存在，是模型自己編的。

My fix wasn't a sterner prompt. I shrank what the model was allowed to touch:
- Every source article gets a number first, and when the model writes a card, all it can give is the number of the article it cites.
- The code then checks back: any card that doesn't cite a real number is thrown out.
- Article links are always carried over from the source data. The model never writes them.

我的修法，不是把提示詞寫得更嚴厲。我把模型能碰的東西縮小了：
- 每一篇原始新聞先編上號碼，模型寫卡片時，只能寫它引用的是第幾號。
- 程式再回頭核對：引用不到真實號碼的卡片，直接丟掉。
- 新聞的連結一律從原始資料帶過來，從不讓模型寫。

The weekly AI picks go further: the model only picks the card numbers worth reading that week. The headline, summary and link all come from the original card.

後來的每週 AI 精選走得更遠：模型只負責挑出這一週最值得看的卡片編號，標題、摘要、連結全部是原本那張卡片的。

I'm paying for a model that can write, and in the end I only let it pick numbers. Is that using AI well, or not knowing how to use it?

我花錢請一個會寫文章的模型，最後卻只讓它挑號碼。這樣算是會用 AI，還是不會用？

## Using AI Well Means Knowing Who Does What // 會用 AI，是知道交給誰

My answer: using AI well isn't about giving commands. It's about knowing who should get each piece of work.

我的答案是：會用 AI，不是會下指令，而是知道每一件事該交給誰。

Most work holds three kinds of tasks, each with its proper owner:
- **Judgment goes to the model.** Which of these dozens of stories really matter? How should they read? That's what models are good at and scripts can't do.
- **Fixed, checkable work goes to scripts.** Dates, links, amounts, whether a list has changed: these have right answers, and a script handles them fast and without mistakes. A model would get them wrong, because what it's good at is sounding right, not being right.
- **Anything that causes damage when wrong stays with me.** Setting the rules, deciding where the checks go, judging whether the results can be trusted: that's my job. People don't need to watch every sentence AI writes. They design the mechanism, so that even when AI hallucinates, the mechanism catches it.

一件工作裡，通常有三種事，各有該交的對象：
- **需要判斷的事，交給模型。** 這幾十則新聞裡，哪幾則真正重要？讀起來該怎麼寫？這是模型擅長、腳本做不到的。
- **固定、可以核對的事，交給腳本。** 日期、連結、金額、名單有沒有變，這些有標準答案，腳本做得又快又不會錯。模型來做反而會出錯，因為它擅長的是「寫得像」，不是「寫得對」。
- **錯了會出事的事，留給自己。** 規則怎麼定、哪裡要設檢查、結果能不能信，這是我的工作。人不用盯著 AI 的每一句話，而是把機制設計好，讓 AI 就算因為幻覺出錯，也有機制兜底。

My briefing has the most extreme example: a monthly comparison of which new companies Australian venture firms have backed. No model is involved at all. The code reads the portfolio lists on the firms' own websites and compares them with last month's. A new name is often a funding round that hasn't hit the news yet. The names come only from links on the firms' sites, so they can't be made up.

我的簡報裡有一個最極端的例子：每個月比對澳洲創投公司投了哪些新公司。這件事完全不用模型。程式直接讀創投官網上的投資名單，和上個月的比對，多出來的名字，常常就是一筆還沒上新聞的融資。名字只來自官網的連結，所以不可能被編出來。

I use the same principle in my own AI memory system, [Engram](/portfolio/engram/): whatever a script can handle, AI doesn't read and write out again.

這個原則，我在自己的 AI 記憶系統 [Engram](/portfolio/engram/) 裡也一樣用：能用腳本處理的事，就不讓 AI 讀了再輸出一遍。

## Work That Causes Damage When Wrong: Design It to Be Mistake-Proof // 錯了會出事的事：設計防呆

I learned the third kind in a factory.

第三種事，我是在工廠學到的。

I used to run a production line at a consumer-electronics plant. A cost-reduction project needed the component mapping updated, and the comparison was done by eye. I put no verification gate on that step. About 500 boards had already gone into SMT when engineering caught the mapping error. All scrapped.

之前我在一座消費性電子廠管產線。有一個降低成本的項目，要更新料件的對照關係，比對靠的是人工目視，我沒有在那道流程上設任何驗證關卡。結果大約 500 片板子已經進了 SMT，工程端才發現對照是錯的，全部報廢。

The real fix afterwards wasn't asking people to be more careful. It was handing the code comparison to a computer: if the codes didn't match, the board was blocked from reaching the next station. Manufacturing calls this poka-yoke, mistake-proofing. The point was never to remind anyone. The point is to leave the wrong thing no path downstream. I wrote about it in [Beyond the Subjects](/posts/beyond_the_subjects/).

那件事之後，真正的修法不是要求大家更仔細，而是把編碼交給電腦比對，對不上就擋住，進不到下一個工站。製造業把這叫做防呆（Poka-Yoke）：重點從來不是提醒人，是讓錯的東西沒有路可以往下走。這段經歷，我寫在〈[Beyond the Subjects](/posts/beyond_the_subjects/)〉裡。

For the two fake stories I used the same method. I can't guarantee the model will never hallucinate, just as I couldn't guarantee back then that people would never misread. But I can guarantee that a card without a real citation number has no path to my phone. The model does the judging, the mechanism stops the errors, and designing the mechanism is a person's job.

那兩條假新聞，我用的是同一個辦法。我沒辦法保證模型永遠不幻覺，就像當年沒辦法保證人永遠不看錯。但我可以保證：引用不到真實號碼的卡片，沒有路可以走到我的手機上。模型負責判斷，機制負責擋錯，而設計機制的，是人。

## Cost Is Also a Question of Who Does What // 成本也是「交給誰」的問題

The same principle solves cost.

這個原則同時解決了成本。

The briefing started on free models. Then the free services got less and less reliable, and the two fake stories came from the free models. I switched to paid DeepSeek, and each run costs a few cents.

簡報一開始用的是免費模型。後來免費的服務越來越不穩，那兩條假新聞，就是從免費模型那邊出來的。我換成付費的 DeepSeek，每跑一次只花幾美分。

I also tried a bigger, more expensive version to make the briefing more reliable. Digging in, I found the problem wasn't model size. The model was spending too much of its budget on thinking and leaving too little room for the answer, so it handed back blanks. Once the budget was tuned, the cheaper version was enough.

我也試過更大、更貴的版本，想讓簡報更可靠。查下去才發現，問題不在模型夠不夠大，而在它花太多預算在「思考」，留給答案的空間不夠，結果交回空白。調好預算之後，便宜的版本就夠用了。

So the answer to cost isn't the cheapest or the strongest. It's handing each task to whatever is just good enough: judgment to the model, fixed work to free scripts, and within models, the tier that is just good enough.

所以成本的問題，答案不是越便宜越好，也不是越強越好，而是把每件事交給剛好夠用的那一個：判斷交給模型，固定的事交給不用花錢的腳本，模型裡再挑剛好夠用的那一級。

## Turn What You've Built Into Something Reusable // 做過的東西，變成可複用的應用

There's another option for "who does it" that people forget: something you've already built.

「交給誰」還有一個常被忘記的選項：交給自己以前做過的東西。

In February 2026 I built [Newsletter Manager](https://github.com/lch99310/newsletter_manager) for myself: GitHub's scheduler checks sites for updates, and an email service sends them to my inbox. No server, no database.

2026 年 2 月，我替自己做了 [Newsletter Manager](https://github.com/lch99310/newsletter_manager)：用 GitHub 的排程功能定時去看網站有沒有更新，再透過一個寄信服務寄到我的信箱。不用伺服器，不用資料庫。

Later, when my site needed a way for readers to subscribe, I didn't start from scratch. I moved the same approach over and added a small subscription-confirmation service: every Saturday morning, if the site has new posts, they go out to subscribers automatically. Daily Digest runs on the same kind of schedule, and the news it produces each day is archived into my private knowledge base every week, so I can look it up later when I analyze a question.

後來我的網站要讓讀者訂閱，我沒有從頭做，而是把同一套做法搬過去，加上一個訂閱確認的小服務：每週六早上，網站有新文章，就自動寄給訂閱的讀者。Daily Digest 也跑在同一種排程上，而它每天產出的新聞，每週又自動歸檔進我的私人知識庫，變成我之後分析問題時查得到的材料。

You can even build on other people's work. The frontier-AI part of Daily Digest uses [follow-builders](https://github.com/zarazhangrui/follow-builders), a source list someone else open-sourced. I didn't rebuild it.

連別人的成果也可以交棒。Daily Digest 裡的 AI 前沿那一份，用的是別人開源整理好的資料來源 [follow-builders](https://github.com/zarazhangrui/follow-builders)，我沒有再做一次。

A small problem I solved for myself in February was reused directly for the site's newsletter, and the same kind of schedule now also runs Daily Digest and the weekly archive. Every time you build something, ask: will I use this again? If so, make it reusable.

一個二月替自己解決的小問題，後來直接複用到網站的週報上；同一種排程，也撐起了 Daily Digest 和每週的歸檔。每做一件事，就問一句：下次還會再用嗎？會，就把它做成可複用的應用。

## What You Hand Off Will Break: Maintenance // 交出去的東西會壞：維護

The last point is the easiest to miss: handing something off doesn't mean you can stop looking after it.

最後一件事最容易被忽略：交出去，不代表不用管了。

The site newsletter was set to go out early every Saturday. In practice, GitHub's scheduled runs were often three to six hours late, and sometimes didn't run at all. I changed it to four time slots, one main run on Saturday plus three catch-up runs across Saturday and Sunday, and added a gate: if it has gone out in the last four days, it doesn't go again, so readers never get two copies.

網站的週報排程，原本設定每週六清晨寄出。實際跑起來，GitHub 的排程常常延遲三到六個小時，有時候乾脆沒有執行。我後來改成排四個時段：週六一次主要的，加上週六、週日三次補寄；再加一道閘門，四天內寄過就不再寄，免得讀者收到兩封。

Same with the briefing. One day the news was unusually thin, and the correct briefing had just one card, but the minimum length I had set rejected it, run after run. The minimum now scales with the day's news volume.

簡報也一樣。有一天新聞特別少，正確的簡報只有一張卡片，卻被我設定的「最少字數」擋掉，連續好幾次判定失敗。後來最少字數改成跟著當天的新聞量調整。

None of this is code you write once. These are systems you keep up. [Engram](/portfolio/engram/) went through three versions for the same reason. Once you hand something off, who watches whether it has broken? That one, too, stays with you.

這些都不是寫一次就好的程式，是要養的系統。[Engram](/portfolio/engram/) 改了三版，也是同一個道理。交出去之後，誰來盯著它有沒有壞？這一件，也只能留給自己。

## Back to the Two Stories // 回到那兩條新聞

So is letting the model only pick numbers using AI well, or not?

所以，只讓模型挑號碼，是會用 AI，還是不會用？

It's using it well. What a model does best is judge which stories matter. What it does worst is guarantee that every link and source is right. Hand the first to the model, the second to a script, and design the mistake-proofing yourself so wrong things have no path through. That's how the briefing arrives on time every morning, with every item traceable to its source.

是會用。模型最擅長的事，是判斷哪些新聞重要；最不擅長的事，是保證每個連結和出處都對。把前者交給它，後者交給腳本，再由自己設計防呆，讓錯的東西沒有路可以走，簡報才能每天早上準時送到，而且每一條都找得到出處。

Before you hand anything to AI, ask three questions:
- **Will I do this again?** If so, make it a script or something reusable.
- **Does it have a right answer?** If so, give it to a script, not a model.
- **Will it cause damage if it's wrong?** If so, design mistake-proofing for it: not a reminder to be careful, but a way for wrong things not to get through.

把任何一件事交給 AI 之前，可以先問三個問題：
- **這件事下次還會再做嗎？** 會，就做成腳本或可複用的應用。
- **它有標準答案嗎？** 有，就交給腳本，不要交給模型。
- **錯了會出事嗎？** 會，就替它設計一道防呆：不是提醒自己小心，是讓錯的東西過不去。

That leaves one last question. Almost all of these methods are in my public code and posts; anyone can copy them. If methods can be copied, what's left between people that can't be?

但這裡還有最後一個問題。這些方法，幾乎都寫在我公開的程式碼和文章裡，誰都抄得走。如果方法抄得走，那人跟人之間，最後還剩下什麼抄不走的東西？

That's what the last part, [Everyone Uses AI Now. But Do You Know What to Build?](/posts/ai-and-people-3/), is about.

這是最後一篇〈[AI 時代，人人都用 AI，但你要知道要做什麼](/posts/ai-and-people-3/)〉要談的事。

---
*© Chung-Hao Lee. All Rights Reserved.
All content on this webpage—including but not limited to text, images, design, code, and multimedia materials—is protected under the international copyright treaties. Unauthorized reproduction, modification, distribution, public transmission, or commercial use is strictly prohibited. Legal action will be taken against infringement.* <br>
*© 李崇豪。保留所有權利。
本網頁之內容（包括但不限於文字、圖片、設計、程式碼及多媒體素材）均受國際著作權條約保護。未經書面授權，嚴禁任何形式之複製、改作、散布、公開傳輸或商業利用。侵權者將依法追訴。*
