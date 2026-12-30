+++
date = '2026-12-30T12:46:00+00:00'
title = "Everyone Uses AI Now. But We Need to Change How We Think and Work"
tags = ['AI Practice Journal', 'Using AI', 'Sharing', '中文']
thumbnail = 'pic.png'
+++


![A person checks a stalled circular workflow on the left. On the right, agents work in parallel within boundaries set by a person. // 左側是逐關人工覆核的循環流程，右側是多個 agent 在人設定的範圍內同時工作。](pic.png)

**AI 時代，人人都用 AI，但思維跟做事方法要跟著調整**

This is the fourth part of my series about what I learned from using AI in 2026.

這是這個系列的第四篇。

<ul style="list-style: none; padding-left: 0; line-height: 1.9;">
  <li style="opacity: .45;"><a href="/posts/ai-and-people-1/">① Everyone Uses AI Now. But Do You Know If It Got It Right? // ① AI 時代，人人都用 AI，但你要知道 AI 做得對不對</a></li>
  <li style="opacity: .45;"><a href="/posts/ai-and-people-2/">② Everyone Uses AI Now. But Do You Know Who Should Do What, and How? // ② AI 時代，人人都用 AI，但你要知道交給誰、怎麼做</a></li>
  <li style="opacity: .45;"><a href="/posts/ai-and-people-3/">③ Everyone Uses AI Now. But Do You Know What to Build? // ③ AI 時代，人人都用 AI，但你要知道要做什麼</a></li>
  <li><strong>④ Everyone Uses AI Now. But We Need to Change How We Think and Work // ④ AI 時代，人人都用 AI，但思維跟做事方法要跟著調整</strong> (this part // 本篇)</li>
</ul>

## I Sent This Article Back Several Times // 這篇文章，我就打回了好幾次

In 2024, all I could build for [MLB Underestimated Player Analyzer](https://lch99310.github.io/Daily_underestimated_MLBplayer_ranking/) was an interface mock-up. With AI, I later turned it into a site that updates every day. *Idea is cheap, show me your product.* Now a few agents can look up data, write code, and run tests at the same time. I can turn an idea into something real much faster.

2024 年，我只做得出 [MLB Underestimated Player Analyzer](https://lch99310.github.io/Daily_underestimated_MLBplayer_ranking/) 的介面草圖。後來靠 AI，把它做成一個每天更新的網站。*Idea is cheap, show me your product.* 現在可以讓幾個 agent 同時查資料、寫程式、做測試，很快可以把想法實踐出來。

<div style="display: flex; flex-wrap: wrap; gap: 20px; width: 100%; align-items: flex-start;">
  <div style="flex: 1 1 280px; min-width: 0;">
    <div style="aspect-ratio: 16 / 9; width: 100%; display: flex; align-items: center; justify-content: center; background: #f3f3f3; border-radius: 8px; overflow: hidden;">
      <img src="pic1.png" alt="Interface mock-up, November 2024" style="width: 100%; height: 100%; object-fit: contain; margin: 0;">
    </div>
    <p style="margin: 8px 0 0; text-align: center; font-size: 0.8em; color: #666;">November 2024: only mock-ups // 2024 年 11 月：只做得出介面草圖</p>
  </div>
  <div style="flex: 1 1 280px; min-width: 0;">
    <div style="aspect-ratio: 16 / 9; width: 100%; display: flex; align-items: center; justify-content: center; background: #f3f3f3; border-radius: 8px; overflow: hidden;">
      <img src="gif1.gif" alt="The live site, February 2026" style="width: 100%; height: 100%; object-fit: contain; margin: 0;">
    </div>
    <p style="margin: 8px 0 0; text-align: center; font-size: 0.8em; color: #666;">February 2026: a site that updates itself every day // 2026 年 2 月：每天自動更新的網站</p>
  </div>
</div>

Writing this very article gave me another problem.

但光是寫這一篇，我就碰到另一個問題。

I asked AI to read a LatePost article about SemiAnalysis and Wall Street. It thought I meant the one about CATL. Once we had the right article, I said we could bring in DeepSeek's Super-agent. It said it understood. One more draft, and DeepSeek was gone.

我請 AI 去看晚點那篇談 SemiAnalysis 和華爾街的文章，它以為我說的是寧德時代那篇。後來找到對的文章了，我說 DeepSeek 的 Super-agent 可以放進去，它也說理解。又改一版，DeepSeek 不見了。

The drafts came back fast. I still had to read each one to see where it had gone off track. If I give ten agents different tasks and all ten have to wait for me to read their work before they can move on, I'm the bottleneck.

稿子交得很快。每份我還是得讀一遍，才看得出它哪裡寫偏了。如果我同時讓十個 agent 做不同的事，十份東西都得等我看過才能往下做，那最後卡點跟瓶頸就是我（人）。

And AI really did get it wrong. I need a way to guide it that catches problems along the way, so I don't have to follow behind and review every step myself.

但 AI 確實做錯了。所以我得想出一個好的方法來引導 AI，讓問題在流程裡就能被抓到，省得我一步一步跟在後面審核。

## People Don't Have to Follow Every Step // 人不用跟著 AI 做每一步

Some models already put out [200 to 300 tokens per second](https://artificialanalysis.ai/models/gpt-oss-120b), and they'll get faster. When something comes back to me, I have to read it, understand it, and think it through. I'm much slower. A few agents can read financial statements, look into supply chains, and pull technical material at the same time. Even in an industry I know, I need time to understand what each source says before deciding whether I can put them together. If every step waits for me, the whole thing slows down.

現在有些模型一秒能輸出 [200 到 300 個 token](https://artificialanalysis.ai/models/gpt-oss-120b)，以後還會更快。但我拿到一份東西，要讀、要懂，還要思考。我的速度比 AI 慢很多。幾個 agent 可以同時去讀財報、查供應鏈、找技術資料。就算這是我熟悉的產業，我也得花時間弄懂每份資料在說什麼，才能判斷它們能不能放在一起看。每一步都等我，整體效率就會低很多。

In [LatePost's piece on SemiAnalysis and Wall Street](https://www.latepost.com/news/dj_detail/3881/), the analysts at hedge fund SALP spent a period with Excel on one side and Claude on the other. Claude did most of the modeling, and they checked it line by line. Later they ran several Claude windows at once and built a system that let agents hand out assignments. Once the work can happen in parallel, should a person still go through each piece the old way?

晚點那篇〈[從 SemiAnalysis 到華爾街，AI 正在改變金融業](https://www.latepost.com/news/dj_detail/3881/)〉講到，對沖基金 SALP 的分析師，有一段時間是一邊開著 Excel，一邊讓 Claude 建模，自己再逐行核對。後來他們同時跑好幾個 Claude 視窗，還做了一個系統，讓 agent 去派工。工作已經可以同時做了，那人還要照原來的方式一份一份看嗎？

**In the AI era, we have to change how we think and work. People set the goal, the direction, the standard, the boundaries, and the way the work will run.** Agents can then get on with the work and check each other. People check at key points that the work is still going in the right direction. They also sign off on the final result. If the work doesn't meet the standard, they send it back.

**在 AI 時代，思路和做事方法都要改。人要先把目標、方向、標準、底線和機制定好**，讓 agent 自己做、彼此檢查。到了關鍵處，人要看方向有沒有偏。最後成果仍然是人驗收，不合格就打回去重做。

There's a rule in DeepSeek's [Super-agent prototype](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/000-philosophy.md) that I think works well. It acknowledges the request and gets on with it. It comes back when it has a result, hits a blocker, or needs someone to make a decision.

DeepSeek 的 [Super-agent 原型](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/000-philosophy.md) 有一條規則我覺得很好。它收到任務先回一聲，接下來自己做。有結果了、卡住了，或者有件事要人決定，再回來找人。

That's how I work now. One agent breaks up the job, hands it out, and brings the results back. Another checks them against what I originally asked for. For this article, the agent doing the checking has to read what I said at the start. It needs to know which LatePost story I meant and why DeepSeek belongs here. Then it can tell if the draft has drifted.

目前我就是這樣做的。我讓一個 agent 負責拆工作、派出去、把結果收回來，再讓另一個 agent 拿原始要求來查。就像這篇文章，幫我檢查的 agent 得先讀我一開始說的話。它要知道我指的是哪篇晚點文章、為什麼要放 DeepSeek，才看得出稿子有沒有偏題。

## Someone Has to Know Which Errors to Catch // 哪些錯能先擋下來，得有人知道

LatePost also described what SemiAnalysis does. A lead agent called WAGS hands out the work. Some agents collect the material and others analyze it. When the same errors keep turning up, such as accounts that don't balance or sources that get mixed up, the team turns them into rules the system can check. Next time, the same mistake can be caught before the work lands on someone's desk.

晚點也寫到 SemiAnalysis 怎麼做。總控 agent WAGS 負責派工，蒐集資料和做分析的 agent 分開。帳目不平、資料來源混用，這些錯如果一再出現，就寫成規則，讓系統自己查。同一種錯，下次可以在送到人手上之前就擋下來。

Some errors are harder. In a benchmark LatePost mentions, some models used an old spreadsheet with clearly listed figures and overlooked the signed agreement. Running the numbers again won't tell you that the wrong document went in. Someone has to ask which document governs this number. If that can be verified, fix the work and send it back. If the documents really do disagree and the choice changes the conclusion, that's when a person needs to decide.

有些錯更麻煩。晚點提到的一項評測裡，有的模型採用了寫得很清楚的舊表格，卻漏看了已經簽署的協議。這時把帳再算一遍，也抓不到它用錯文件。要有一道檢查去問，這筆數字到底以哪份文件為準？查得出來，就改完再交。如果文件真的有衝突，而且用哪一份會改變結論，這時就該拿回來讓人判斷。

People who know a field well can explain these things more clearly. Someone who's worked on mergers and acquisitions knows which document counts and which assumptions would force the team to revisit the whole deal. They might also notice that two pieces of data that seem unrelated can test the same thing. **That's why experienced specialists are in such high demand.** What they know and what they've seen help them find connections between seemingly unrelated things that AI still misses.

熟悉一個領域的人，比較能把這些事講清楚。做過併購的人知道哪份文件算數，也知道哪些假設一動，整個案子就得重看。他還可能看得出，兩份表面沒關係的資料，其實可以拿來驗證同一件事。**這就是為什麼有經驗的資深專家，大家都搶著要。** 他們的經驗和能力，能幫他們在看似無關的點之間，找出 AI 目前還看不出來的那條線。

![An experienced analyst spots a link between two points in a wall of unrelated-looking data. // 資深專家在雜亂的資料中，看出兩個看似無關的點之間的連結。](expert.png)

## When It's My Turn to Decide, Let Me See What Matters // 輪到我判斷，就讓我看得懂

[Reality View in Tesla FSD v15](https://wccftech.com/tesla-is-running-a-1-billion-parameter-ai-model-inside-its-cars-to-generate-real-time-visuals-at-36-fps/) made me think of another problem. You can show the same stretch of road with points, lines, and shapes, or you can show it the way it looks when you're driving. Where's that car next to mine, and how far away is it? I already know how to read a road. When the display looks familiar, it's easier to see what's happening.

[Tesla FSD v15 的 Reality View](https://wccftech.com/tesla-is-running-a-1-billion-parameter-ai-model-inside-its-cars-to-generate-real-time-visuals-at-36-fps/) 讓我想到一件事。同一段路，可以用點、線、面來表示，也可以呈現成開車時熟悉的樣子。旁邊那台車在哪裡，離我多遠？道路的樣子我認得，看到畫面就比較容易懂。

<figure>
  <img src="fsd-comparison.png" alt="An abstract road display using boxes and lane lines compared with a familiar-looking view of the same road. // 左邊用方塊和線條表示道路，右邊用熟悉的道路場景呈現相同路況。" width="1672" height="941" loading="lazy">
  <figcaption style="text-align: center; font-size: 0.8em; color: #666;">Illustration of two ways to show the same stretch of road // 同一路況的兩種介面呈現示意</figcaption>
</figure>

It's the same problem I was thinking about when I wrote about HTML in [Beyond the Interface](/posts/beyond-the-interface-designing-a-common-language-for-humans-and-ai/). AI can read structured text directly. Give that same material a good visual form and people can understand it much faster.

我在〈[Beyond the Interface](/posts/beyond-the-interface-designing-a-common-language-for-humans-and-ai/)〉寫 HTML 時，想的也是這個問題。同一份資料，AI 可以直接讀結構化文字。但如果把 AI 看的結構化文字做好可視化，就能讓人更快理解。

Take those two documents. I want to see which agent used the old spreadsheet, which used the signed agreement, and how far apart the results are. Put those three things together and I know which page to check. Give me two reports as they came back and I have to find it all myself. Once again, the work is waiting on me.

就拿那兩份文件來說。我想看到的是，哪個 agent 用了舊表，哪個用了正式協議，兩個結果差多少。三樣東西排在一起，我就知道要去查哪一頁。要是把兩份報告原封不動交給我，我就得自己找一遍，最後又卡在我這裡。

## AI Got Faster. We Have to Change How We Work. // AI 的速度變了，人的做法也要跟著改

One person can now put a lot of agents to work at the same time. If every step still has to wait for me to read it and nod, adding more agents just gives me more things to go through.

進入 AI 時代，一個人可以同時讓很多 agent 做事。如果每一步都還得等我看過、點頭才能繼續，多開幾個 agent，最後也只是多了幾份東西等我看。

**A person shouldn't be the bottleneck for the whole workflow.** My job is to make the direction, standards, and boundaries clear, then build the checks into the work. More agents can work at once and check each other. At the points that matter I can see what's going on and make the decision. And when the work comes back, I can tell where it falls short and where it's better than I expected.

**人不應該成為整個流程的瓶頸。** 我該做的是把方向、標準和底線講清楚，把檢查做進流程，讓更多 agent 可以同時做事、彼此核對。到了關鍵處，我看得懂狀況，就能做決定。最後拿到成果，我也得看得出哪裡沒達標、哪裡比我原先想的更好。

Then adding an agent might mean getting one more thing done, trying one more way to solve the problem, or getting a good result I hadn't thought of. That's where I think it's worth changing how we think and work in the AI era.

這樣一來，增加一個 agent，就有機會多做一件事、多試一個方法，甚至做出我原本沒想到的好結果。這才是我覺得在 AI 時代，值得改變思路和做事方法的地方。

---
*© Chung-Hao Lee. All Rights Reserved.
All content on this webpage—including but not limited to text, images, design, code, and multimedia materials—is protected under the international copyright treaties. Unauthorized reproduction, modification, distribution, public transmission, or commercial use is strictly prohibited. Legal action will be taken against infringement.* <br>
*© 李崇豪。保留所有權利。
本網頁之內容（包括但不限於文字、圖片、設計、程式碼及多媒體素材）均受國際著作權條約保護。未經書面授權，嚴禁任何形式之複製、改作、散布、公開傳輸或商業利用。侵權者將依法追訴。*
