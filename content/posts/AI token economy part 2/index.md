+++
date = 2026-12-26T00:00:00+00:00
title = "【Passport to AI Era Special Edition】When Intelligence Becomes a Commodity, Part II: Where Does the Price Stop?"
slug = "when-intelligence-becomes-a-commodity-part-2"
tags = ["AI", "Passport to AI Era", "中文"]
thumbnail = "cover.png"
draft = false
+++

## 當智慧成為大宗商品（二）：價格會停在哪裡

In the last full week of November 2026, OpenRouter processed 250 trillion tokens. In the first week of December a year earlier, the figure was 5.4 trillion.[¹]

2026 年 11 月最後一個完整的星期，OpenRouter 處理了 250 兆個詞元(Token)。前一年 12 月初的那一週，這個數字是 5.4 兆。[¹]

Volume rose more than fortyfold. Price went the other way. On the same platform, the average price paid per million tokens fell from $0.88 in early January to $0.14 in late November, a drop of 84%.[¹] Most of that came from caching and from users switching to open-source models. List-price cuts did only a small part of the work. Either way, a dollar now buys about six times as many tokens as it did in January.

用量放大了四十多倍，價格卻往反方向走。同一個平台上，每百萬詞元的實付均價在 1 月初是 0.88 美元，到 11 月下旬只剩 0.14 美元，跌了 84%。[¹] 跌幅主要來自快取，以及使用者改用開源模型，牌價下調只占一小部分。同樣一筆錢，現在買得到的詞元是年初的六倍。

In June, I argued in [*When Intelligence Becomes a Commodity*](/posts/ai-token-economy/) that tokens would be metered like electricity or natural gas, and that their price would keep sliding toward the lowest layer of cost. Six months on, that is happening, and it reaches well beyond the models. A chipmaker's order book, a cloud company's depreciation schedule and a kilowatt-hour in Inner Mongolia look like three unrelated businesses. They belong on the same ledger.

今年 6 月，我在[〈當智慧成為大宗商品〉](/posts/ai-token-economy/)裡寫過一個判斷：詞元會像電力、天然氣一樣按量計價，價格會一路往最底層的成本靠近。半年過去，這件事正在發生，而且牽動的東西比模型本身多得多。晶片廠的訂單、雲端公司的折舊、內蒙古的一度電，看起來是三門不相干的生意，都記在同一筆帳上。

This piece follows that ledger to the bottom. It asks one question: **where does the price stop?**

這篇文章想把這筆帳往下算完。問題只有一個：**價格會停在哪裡？**

My answer is that demand and supply push cost down from two directions until it reaches the bottom layer, which is power. The cost of the transition falls on those who invest first.

我的答案是，需求和供給會從兩個方向把成本往下推，推到最底層的電為止。代價則由過渡期先出錢的人承擔。

![System map: faster model iteration and surging token volume on the demand side, and expanding capacity and cheaper equipment on the supply side, lower the cost per token; cheaper chips and data centers raise power's share of cost, and price moves toward power. On the right, shorter model lives and expensive equipment make payback harder.](fig1-system-map.png)

<details>
<summary>中文圖</summary>

![系統圖：需求側的模型迭代與詞元暴增、供給側的擴產與降價，詞元量攤薄與晶片降價讓每個詞元的成本下降，晶片與機房降價讓電費占比上升，價格往電靠近；右側是舊模型壽命縮短與高價設備造成的回本壓力](fig1-system-map-zh.png)

</details>

---

## The top keeps rising. Everything else keeps falling // 頂層越開越高，其餘一路往下

Start with an apparent contradiction. If tokens are getting cheaper, why do the best models cost more?

先看一個表面上的矛盾。詞元(Token)明明越來越便宜，為什麼最強的模型反而更貴？

Because the market added a new tier on top. This year, Anthropic introduced Fable and OpenAI introduced Astra. Both launched at $10 per million input tokens and $50 per million output tokens, well above the same companies' existing flagships.[²] Measured by the cost of finishing a task, the gap is starker. In Artificial Analysis's tests, run at the highest reasoning setting, Fable 5.2 costs $32.67 per task and DeepSeek V4.1 Flash costs $1.17, a 28-fold difference. Their capability scores are 62 and 40. Fable 5.2 is the most expensive model on the board, and there is plenty in between: GPT-6.2 Sol scores 54 at $1.14 per task.[³]

因為市場在上面多蓋了一層。今年，Anthropic 推出 Fable，OpenAI 推出 Astra，兩個系列剛上市時，每百萬輸入詞元 10 美元、輸出 50 美元，比同公司原本的旗艦高出一截。[²] 如果換成「做完一件任務要花多少錢」，差距更清楚。在 Artificial Analysis 的評測裡，以最高推理檔執行，Fable 5.2 每件任務要 32.67 美元，DeepSeek V4.1 Flash 是 1.17 美元，前者是後者的 28 倍，兩者的能力指數分別是 62 和 40。Fable 5.2 是榜上最貴的一款，中間還有許多選擇，例如 GPT-6.2 Sol 得 54 分，每件只要 1.14 美元。[³]

The top tier is expensive, but it is not standing still. By version 5.2, Fable's list price had already come down from $10/$50 to $8/$40.[²] The new tier started getting cheaper almost as soon as it appeared.

頂層更貴，但沒有停在原地。Fable 從第一代到 5.2 版，牌價已經從 10／50 美元降到 8／40 美元。[²] 新的一層蓋起來之後，也立刻開始往下走。

I kept the split from Part I: closed flagships count as frontier, while open-source and small models count as commodity. After I added the newest models and reran the regression, frontier list prices fall each year to roughly 70–80% of the year before, depending on how the top tier is treated. Extend that slope and frontier prices enter the range of power cost from the second half of the 2030s onward.[⁴]

沿用上一篇的分法，閉源旗艦算旗艦，開源模型和小型模型算大眾。把新推出的模型補進樣本，重新跑一次回歸，結果是：旗艦牌價每年大約降到前一年的七到八成，看頂層怎麼歸類。沿著這個斜率往前延伸，2030 年代後半以後，旗艦模型的價格會進入電力成本的範圍。[⁴]

![Scatter chart: frontier list prices have drifted down since 2021, and the extrapolated trend meets the $0.033 power cost line in the second half of the 2030s or later; the commodity list-price regression falls about 15% a year; DeepSeek V4.1 Flash, at $0.019 paid, is already below that line.](fig2-price-trend.png)

<details>
<summary>中文圖</summary>

![散布圖：旗艦模型牌價自 2021 年以來緩步下降，外推在 2030 年代後半以後碰到每百萬詞元 0.033 美元的電力成本線；大眾模型的牌價回歸線每年降約一成五；DeepSeek V4.1 Flash 實付 0.019 美元已低於該線](fig2-price-trend-zh.png)

</details>

Commodity models are falling too. Put open-source models from DeepSeek, Qwen, GLM, MiniMax, Kimi, NVIDIA and Mistral together with the small models from each lab, and list prices drop by about 15% a year on average. Prices vary widely from model to model, so the margin of error is large. List prices fall slowly because each generation is more capable, and open-source labs have also released stronger models at higher prices. What users actually pay has fallen much faster: on OpenRouter, the average price paid for open-source models dropped 79% between early January and late November.[¹] Another way to look at it is what it costs to buy the same capability. Epoch AI estimates that this cost drops 47% every quarter, which leaves about one-thirteenth after a year.[⁵]

大眾模型也在往下走。把 DeepSeek、Qwen、GLM、MiniMax、Kimi、NVIDIA、Mistral 等開源模型，和各家的小型模型放在一起，牌價平均每年降約一成五。各款價格差很多，這個估計的誤差不小。牌價降得慢，是因為每一代的能力都在提高，開源陣營也推出了更強、定價更高的模型。使用者實際付的錢降得快得多：OpenRouter 上，開源模型的實付均價從年初到 11 月下旬跌了 79%。[¹] 還有一種看法，是看「買到同樣的能力要花多少錢」。Epoch AI 的估計是，達到同等能力的成本每季下降 47%，一年下來只剩十三分之一左右。[⁵]

The lowest diamond on the chart is the October release of DeepSeek V4.1 Flash. Users on OpenRouter paid an average of $0.019 per million tokens for it, below the power cost line I drew six months ago.[¹] That does not mean it sells for less than its electricity. AI agents reread the same context again and again, caching spares most of the repeated computation, and each token now uses less power. The line itself is moving down.

圖上最低的那個菱形，是 DeepSeek V4.1 Flash 的 10 月版。它在 OpenRouter 上的實付均價是每百萬詞元 0.019 美元，已經低於我半年前畫的電力成本線。[¹] 這不代表它賣得比電費還便宜。AI agent 會反覆讀取同一份上下文，快取省下大部分的重複計算，每個詞元用的電也跟著變少，那條線本身正在往下移。

So prices are not falling evenly. New tiers open at the top, and each one then begins to sink. Who is using the top, and who is using the bottom?

所以價格不是平均地下跌。它分成兩層：頂層不斷往上開，開出來的每一層再往下掉。那麼，誰在用頂層，誰在用底層？

---

## Hard tasks go to the frontier, daily work to commodity models // 難的任務用旗艦，日常任務用大眾模型

Part I assumed that about 80% of tokens would flow to commodity models, and that only work such as frontier research, quantitative finance and complex planning would justify a flagship price. This year's data shows the split more clearly.

上一篇有一個假設：大約八成的詞元(Token)會流向大眾模型，只有前沿科研、量化、複雜規劃這類工作，才值得付旗艦的價格。今年的數據讓這個分工看得更清楚。

On OpenRouter, open-source models took 78% of tokens in late November and only about a quarter of spending. Closed models were the mirror image.[¹] Open versus closed is not exactly the same as commodity versus frontier, but the pattern is the same.

在 OpenRouter 上，開源模型 11 月下旬拿走 78% 的詞元，花費卻只占四分之一左右。閉源模型剛好相反。[¹] 開源與閉源不完全等於大眾與旗艦，但方向是一致的。

![Bar chart: open-source models account for 78% of tokens and about 26% of spending; closed models account for 22% of tokens and about 74% of spending.](fig3-volume-vs-spend.png)

<details>
<summary>中文圖</summary>

![長條圖：開源模型占詞元量 78%，花費約 26%；閉源模型占詞元量 22%，花費約 74%](fig3-volume-vs-spend-zh.png)

</details>

At the level of tasks, the division is sharper still. Across 37 task types in October and November, the new DeepSeek V4.1 Flash led token volume in 29, while Claude Opus 5.5 led spending in 18. In software implementation, the DeepSeek model handled 33% of tokens. Opus handled 3.5% and collected 27% of the money.[¹]

拆到任務層級，分工更鮮明。10 月到 11 月的 37 類任務裡，DeepSeek V4.1 Flash 的新版在 29 類拿下詞元量第一，Claude Opus 5.5 則在 18 類拿下花費第一。以寫程式來說，前者處理了 33% 的詞元；後者只處理 3.5%，卻收走 27% 的錢。[¹]

The most expensive text work is math and logic, at an average of $1.01 per million tokens, more than six times the price of software implementation. OpenRouter's explanation is that advanced math leans heavily on frontier models and long chains of reasoning.[¹]

最貴的文字任務是數學與邏輯，每百萬詞元平均 1.01 美元，是寫程式的六倍以上。OpenRouter 的解釋是，解高等數學需要大量使用前沿模型，推理過程也特別長。[¹]

This is what commodity markets tend to look like. Frontier models are expensive and used sparingly. Commodity models are cheap and used in bulk. Most of what people do in a day, such as writing email, summarizing, sorting, answering customers or fixing a few lines of code, needs only a commodity model.

這就是大宗商品市場常見的樣子。旗艦模型賣得貴、用得少，大眾模型賣得便宜、用得多。大多數人每天要做的事，寫信、摘要、分類、客服、改一段程式，用大眾模型就夠了。

Once commodity models are good enough, volume takes off. And volume changes the structure of cost.

大眾模型一旦夠用，量就會暴增。而量，會改變成本的結構。

---

## More volume, thinner cost // 量越大，成本越薄

When a company builds a data center and fills it with chips, the money is gone on day one. Every additional token spreads that fixed cost a little thinner. Power is different. It is a variable cost: each extra token takes a little more electricity, and volume cannot dilute it. As fixed costs thin out, power is what remains at the bottom.

蓋一座機房、買一批晶片，錢在第一天就花掉了。之後每多產出一個詞元(Token)，攤薄的固定成本就少一點。電不一樣，電是變動成本，每多產出一個詞元，就要多用一點電，沒辦法靠量攤掉。固定成本越攤越薄，留在底部的就是電。

Google is the easiest case to observe. In May 2025 it processed 480 trillion tokens a month. A year later it processed 3.2 quadrillion, 6.7 times as many.[⁶] Over the same period, quarterly depreciation at its parent, Alphabet, went from $5.0 billion to $7.1 billion, or 1.4 times.[⁷] Divide one by the other, roughly, and the depreciation carried by each token fell by nearly 80%.

Google 是最容易觀察的例子。2025 年 5 月，它每個月處理 480 兆個詞元；一年後是 3,200 兆，成長 6.7 倍。[⁶] 同一段時間，母公司 Alphabet 的單季折舊從 50 億美元增加到 71 億美元，只有 1.4 倍。[⁷] 粗略相除，每個詞元分到的折舊少了將近八成。

![Bar chart: Google's monthly tokens grew 6.7 times in a year while quarterly depreciation grew 1.4 times.](fig4-google-dilution.png)

<details>
<summary>中文圖</summary>

![長條圖：Google 每月詞元量一年成長 6.7 倍，單季折舊 1.4 倍](fig4-google-dilution-zh.png)

</details>

China's volume is growing faster. Official figures put daily token use at 100 billion in early 2024 and more than 140 trillion by the end of March 2026, a 1,400-fold increase in a little over two years.[⁸] The demand to absorb those fixed costs is already there.

中國的量長得更快。國家數據局的數字是，2024 年初每日詞元調用量為 1,000 億，2026 年 3 月底超過 140 兆，兩年多放大了 1,400 倍。[⁸] 需求端的規模已經在那裡，等著把固定成本攤開。

Dilution is only the first step, though. When a chip produces more tokens from the same electricity, each token carries less depreciation and less power. The ratio between the two does not change. For an owned GB300, I estimate a cost of about $2.99 an hour, of which power is only 6%.[⁹] For price to approach the cost of power, the chips and the buildings around them have to get cheaper.

不過攤薄只是第一步。當一顆晶片用同樣的電產出更多詞元，每個詞元分到的折舊變少，電費也一起變少，兩者的比例並沒有改變。以一顆自有的 GB300 估算，每小時成本約 2.99 美元，其中電費只占 6%。[⁹] 要讓價格真正貼近電費，晶片和機房本身得便宜下來。

Will they? Several industries have been down this road in the past fifteen years.

它們會便宜下來嗎？過去十五年，有幾個產業走過同一條路。

Solar modules fell 95% in price between 2010 and 2025.[¹⁰] Battery packs fell 92% between 2010 and 2026.[¹¹] Mature-node chips have felt similar pressure: in late 2024, Chinese foundries were quoting 12-inch wafers as much as 40% below their Taiwanese peers.[¹²] The three have something in common. At some point, Chinese manufacturers entered at scale, supply jumped, and buyers everywhere paid less.

太陽能模組從 2010 年到 2025 年降了 95%。[¹⁰] 電池組從 2010 年到 2026 年降了 92%。[¹¹] 成熟製程的晶片也有類似的壓力，2024 年底，中國晶圓廠的 12 吋報價一度比台灣同業低了最多 40%。[¹²] 這三個產業有一個共同點：中國廠商在某個時間點之後大規模投產，供給大增，全世界的買家都拿到更低的價格。

![Line chart: solar module prices fell 95% from 2010 to 2025 and battery packs fell 92% from 2010 to 2026, both with rebounds along the way.](fig5-learning-curves.png)

<details>
<summary>中文圖</summary>

![折線圖：太陽能模組價格 2010 至 2025 年降 95%，電池組 2010 至 2026 年降 92%，途中都曾回漲](fig5-learning-curves-zh.png)

</details>

AI chips are at the early end of that curve. Late this year, export rules for chips tightened again. Whether the rules are right is outside the scope of this article. What matters here is their effect on supply: some of what Chinese buyers used to import now has to be made locally. The demand has not gone away, so whatever cannot be bought becomes an order for local capacity.

AI 晶片現在站在這條曲線的前段。今年底，晶片的出口規則又一次收緊。規則本身的是非不是這篇文章要討論的，我們只看它對供給做了什麼：原本可以向外買的，現在要自己做。需求還在，買不到的部分就變成本地產能的訂單。

In the short run, that makes things more expensive. In September, quotes for Huawei's Ascend 950DT rose 20% to 50% in two months because high-bandwidth memory was scarce.[¹³] Advanced chips are also far harder to make than solar panels. Equipment, yield and memory each take time.

短期內，這會讓東西變貴。今年 9 月，華為昇騰 950DT 的報價在兩個月內上漲了 20% 到 50%，原因是高頻寬記憶體短缺。[¹³] 先進製程也比太陽能難得多，設備、良率、記憶體，每一項都需要時間。

But look again at the two lines on the chart. Neither falls in a straight line. Solar rose 13% between 2020 and 2022, batteries rose 5% in 2026, and some mature-node quotes recovered by about 10% this year.[¹⁰][¹¹][¹²] Shortages raise prices, and higher prices bring in more builders. When the capacity arrives, prices return to their earlier direction.

但回頭看圖上那兩條線，它們也不是一路往下。太陽能在 2020 到 2022 年間漲過 13%，電池在 2026 年漲了 5%，成熟製程的部分報價今年也回升了約 10%。[¹⁰][¹¹][¹²] 短缺會抬高價格，也會吸引更多人來蓋產能。產能蓋好之後，價格就回到原本的方向。

If AI chips and data centers follow solar, the cost structure turns over.

如果 AI 晶片和機房重走一次太陽能的路，成本結構會整個翻過來。

![Bar chart: power is 6% of cost today, 19% if only chips fall 95%, 25% if chips and data centers both fall 80%, and 57% if both fall 95%.](fig6-power-share.png)

<details>
<summary>中文圖</summary>

![長條圖：電費占比現在 6%，只有晶片降 95% 時 19%，晶片與機房都降 80% 時 25%，都降 95% 時 57%](fig6-power-share-zh.png)

</details>

If only chips get cheaper, power's share rises from 6% to 19%. If chips and data centers both fall 95%, power reaches 57% and becomes the largest item. At that point, the price of electricity is the first thing that decides cost.

只有晶片降價，電費占比會從 6% 升到 19%。晶片和機房都降 95%，電費就占到 57%，成為最大的一項。走到那一步，電價就是決定成本的第一個因素。

That is good news for users. For those paying to build data centers today, it is a different story.

這條路對使用者是好消息。對今天出錢蓋機房的人，就是另一回事了。

---

## The transition bill: financial risk is on the high side // 過渡期的帳：財務風險偏高

The more you believe prices are heading toward the cost of power, the more you should worry about equipment bought at today's prices.

越相信價格會往電力成本走，就越該擔心今天用高價買進的設備。

A simple calculation shows why. Suppose a set of equipment lasts five years, with constant output and utilization, while token prices fall each year to 1/1.4 of the year before, within the range of the regression above. Over five years, that equipment brings in only 57% of what it would have earned at flat prices, and 60% of the total has to be collected in the first two years.[¹⁴]

道理可以用一個簡單的算式說明。假設一批設備用五年，產出和使用率都不變，詞元(Token)價格每年降到前一年的 1/1.4，落在前面回歸結果的範圍裡。五年下來，這批設備能收到的錢只有價格不變時的 57%，而且其中六成要在頭兩年收回來。[¹⁴]

![Bar chart: with prices falling to 1/1.4 of the prior year, annual revenue from the same equipment runs 100, 71, 51, 36 and 26 over five years.](fig7-payback.png)

<details>
<summary>中文圖</summary>

![長條圖：價格每年降到前一年的 1/1.4 時，設備五年收入依序為 100、71、51、36、26](fig7-payback-zh.png)

</details>

Better software can squeeze more tokens out of the same chip and slow the decline. But competitors are making the same improvements, and the savings soon turn into another round of price cuts.

軟體優化可以讓同一顆晶片產出更多詞元，把下滑的速度拖慢。但競爭對手也在做同樣的優化，省下來的成本很快又變成降價。

**Models are replaced faster and faster.** Between November 2025 and December 2026, Claude Opus went through seven versions, one every 65 days on average.[²] OpenRouter compared 11 major model families at the start and end of the year and found that seven had cheaper successors. The largest cut, for Haiku, was 85%.[¹] When the new model is better and cheaper, customers move, and the old one has less time left to earn. Its first competitor is often its own successor.

**模型換得越來越快。** 從 2025 年 11 月到 2026 年 12 月，Claude Opus 出了七個版本，平均 65 天一代。[²] OpenRouter 比較了 11 個主要模型系列年初與年底的版本，有 7 個系列的後繼款賣得更便宜，降幅最大的 Haiku 便宜了 85%。[¹] 新模型更強、更便宜，客戶自然往新的那一邊移動，舊模型還能收錢的時間就跟著縮短。它的第一個對手，往往是自己的下一代。

Equipment is depreciated over years. Models sell for months. That mismatch is already visible in the filings.

設備要折舊好幾年，模型的銷售期卻以月計算。這個落差，已經出現在財報上。

**Spending is running ahead of cash.** In the third quarter of 2026, Amazon, Alphabet, Meta and Microsoft spent a combined $202 billion on capital expenditure, against $175.5 billion in operating cash flow. Three of the four spent more on equipment in the quarter than their operations brought in. Amazon's gap was the widest. Microsoft still had room to spare.[⁷]

**支出跑在現金前面。** 2026 年第三季，Amazon、Alphabet、Meta、Microsoft 的資本支出合計 2,020 億美元，營運現金流是 1,755 億美元。四家裡有三家，單季花在設備上的錢超過本業賺進的現金，其中 Amazon 差距最大，Microsoft 則還有餘裕。[⁷]

**Depreciation is running ahead of revenue.** Depreciation at the four rose 46% from a year earlier, while revenue rose 18%. Some of the equipment bought in the third quarter has not even started to depreciate. Another year at this pace would add about $25 billion in depreciation per quarter, equal to a fifth of the group's current quarterly operating income.[⁷][¹⁵]

**折舊跑在營收前面。** 四家的折舊比一年前增加 46%，營收增加 18%。而第三季買進的設備，還有一部分沒開始折舊。照這個速度再花一年，每季大約會多出 250 億美元的折舊，相當於四家目前單季營業利益的兩成。[⁷][¹⁵]

![Bar charts: capital spending exceeds operating cash flow at Amazon, Meta and Alphabet but not at Microsoft; depreciation grew 39% to 56% at the four companies, faster than revenue at each.](fig8-capex-depreciation.png)

<details>
<summary>中文圖</summary>

![長條圖：Amazon、Meta、Alphabet 的資本支出高於營運現金流，Microsoft 較低；四家折舊年增率 39% 至 56%，都高於營收年增率](fig8-capex-depreciation-zh.png)

</details>

To judge these companies' earnings, look at operating income rather than net income. Alphabet reported $112.2 billion in net income for the second quarter, but $98.0 billion of non-operating income sat behind it, mostly gains on equity holdings that have little to do with selling compute.[⁷]

看這些公司的獲利，要看營業利益，少看淨利。Alphabet 第二季淨利 1,122 億美元，但其中營業外收入就有 980 億，多半來自持股的評價利益，跟賣算力沒有直接關係。[⁷]

The four giants still have enormous core businesses. Together they earned $127.6 billion in operating income in the third quarter, enough to survive a misjudgment. Two other groups have thinner cushions.

四大科技公司還有龐大的本業撐著，第三季營業利益合計 1,276 億美元，承受得起判斷錯誤。緩衝較薄的是另外兩種公司。

The first is companies using more leverage to catch up. Over its last two quarters, Oracle spent $59.3 billion on capital expenditure against $29.5 billion in operating cash flow. SpaceX, which now includes xAI, spent $19.6 billion in the third quarter against $9.6 billion.[⁷]

一種是用更高的槓桿追趕的人。Oracle 最近兩季的資本支出合計 593 億美元，營運現金流是 295 億。合併了 xAI 的 SpaceX，第三季資本支出 196 億美元，營運現金流 96 億。[⁷]

The second is the model companies themselves. Anthropic's IPO filing offers an unusually complete set of numbers. In the first half of 2026 it had $16.3 billion in revenue and, after the cost of serving customers, $13.9 billion in gross profit. But it also spent $9.7 billion on research and development in the same six months, more than the $6.3 billion it spent in all of 2025. From 2023 through the first half of this year, cumulative gross profit was about $15.4 billion, still below cumulative R&D of $18.8 billion.[¹⁶] The money comes in and goes straight into the next model.

另一種是模型公司自己。Anthropic 的上市文件提供了少見的完整數字。2026 年上半年營收 163 億美元，扣掉服務客戶的成本後，毛利 139 億。但同一段時間，研發花了 97 億，比 2025 年全年的 63 億還多。從 2023 年算到今年上半年，累計毛利大約 154 億美元，仍低於累計研發支出的 188 億。[¹⁶] 賺進來的錢，馬上變成下一代模型的成本。

The same arithmetic holds across the Pacific. According to press reports on their results, Tencent had negative free cash flow of RMB 69.1 billion in the third quarter, mainly because of prepayments for compute, and Alibaba's was negative RMB 34.5 billion.[¹⁷] For the four U.S. companies, operating cash flow less capital expenditure came to about negative $26.5 billion.[⁷] Definitions differ slightly from company to company. The direction does not.

同樣的帳在太平洋的另一邊也成立。根據媒體對財報的報導，騰訊第三季自由現金流是負 691 億人民幣，主要來自預付的算力採購；阿里巴巴是負 345 億。[¹⁷] 美國四家以營運現金流減去資本支出計算，合計約負 265 億美元。[⁷] 各公司的定義略有不同，方向是一樣的。

Put the pieces together. Equipment lasts for years and models for months, prices fall every year, and spending is running ahead of cash. **Financially, the risk in this round of investment is on the high side.** That does not make the demand unreal. Railways and fiber-optic networks both showed that infrastructure can change the world while the people who paid for it first lose money.

把這幾件事放在一起看：設備的壽命以年計，模型的壽命以月計，價格每年往下走，支出又跑在現金前面。**從財務上看，這一輪投資的風險偏高。** 這不代表需求是假的。鐵路和光纖的歷史都說明，一項基礎建設可以徹底改變世界，同時讓最早出錢的人賺不到錢。

So when the transition ends and the equipment has been written off, what advantage is left?

那麼，當過渡期結束、設備折舊完畢，留下來的優勢會是什麼？

---

## Back to the five-layer cake: power is at the bottom // 回到五層蛋糕：最底層是電

Jensen Huang draws the AI industry as a five-layer cake. From the bottom up, it runs energy, chips, infrastructure, models and applications. He calls energy "the first principle of AI infrastructure and the binding constraint on how much intelligence the system can produce."[¹⁸]

黃仁勳把 AI 產業畫成一塊五層蛋糕，由下往上是能源、晶片、基礎設施、模型、應用。他對最底層的描述是：能源是 AI 基礎設施的第一性原理，也決定了整個系統能產出多少智慧。[¹⁸]

Place the United States and China on that picture, and their strengths fall in different layers.

把美國和中國放進這張圖，兩邊的強項剛好錯開。

<table>
  <thead>
    <tr>
      <th style="width:20%; text-align:left; vertical-align:top;">Layer<br><span style="font-weight:400; opacity:.7;">層</span></th>
      <th style="width:40%; text-align:left; vertical-align:top;">United States<br><span style="font-weight:400; opacity:.7;">美國</span></th>
      <th style="width:40%; text-align:left; vertical-align:top;">China<br><span style="font-weight:400; opacity:.7;">中國</span></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="vertical-align:top;"><strong>Applications</strong><br><span style="font-weight:400; opacity:.7;">應用</span></td>
      <td style="vertical-align:top;">High revenue. OpenAI and Anthropic have a combined run rate of about $131 billion [¹⁹]<br><span style="font-weight:400; opacity:.7;">收入高。OpenAI 與 Anthropic 年化營收合計約 1,310 億美元</span></td>
      <td style="vertical-align:top;">High volume. More than 140 trillion tokens a day nationwide [⁸]<br><span style="font-weight:400; opacity:.7;">用量大。全國每日超過 140 兆詞元(Token)</span></td>
    </tr>
    <tr>
      <td style="vertical-align:top;"><strong>Models</strong><br><span style="font-weight:400; opacity:.7;">模型</span></td>
      <td style="vertical-align:top;">Leads in capability. Top index score of 65 [³]<br><span style="font-weight:400; opacity:.7;">能力領先。評測指數最高 65</span></td>
      <td style="vertical-align:top;">Leads in open source. Top score of 43, at low prices [³]<br><span style="font-weight:400; opacity:.7;">開源領先，指數最高 43，價格低</span></td>
    </tr>
    <tr>
      <td style="vertical-align:top;"><strong>Infrastructure</strong><br><span style="font-weight:400; opacity:.7;">基礎設施</span></td>
      <td style="vertical-align:top;">Heavy investment. Four companies' quarterly capital spending is about 10 times that of Tencent, Alibaba and Baidu combined [⁷][¹⁷]<br><span style="font-weight:400; opacity:.7;">投入大。四家單季資本支出約為騰訊、阿里、百度合計的 10 倍</span></td>
      <td style="vertical-align:top;">Built quickly, not yet full. Rack occupancy of 71.4% [²⁰]<br><span style="font-weight:400; opacity:.7;">建得快，但沒用滿。機架上架率 71.4%</span></td>
    </tr>
    <tr>
      <td style="vertical-align:top;"><strong>Chips</strong><br><span style="font-weight:400; opacity:.7;">晶片</span></td>
      <td style="vertical-align:top;">Leads in advanced design; most leading-edge manufacturing is done in Taiwan<br><span style="font-weight:400; opacity:.7;">掌握最先進的設計，先進製程多由台灣代工</span></td>
      <td style="vertical-align:top;">Local capacity expanding; supply tight for now [¹³]<br><span style="font-weight:400; opacity:.7;">本地產能擴充中，短期供應偏緊</span></td>
    </tr>
    <tr>
      <td style="vertical-align:top;"><strong>Energy</strong><br><span style="font-weight:400; opacity:.7;">能源</span></td>
      <td style="vertical-align:top;">Generated 4.43 trillion kWh in 2025 [²¹]<br><span style="font-weight:400; opacity:.7;">2025 年發電 4.43 兆度</span></td>
      <td style="vertical-align:top;">Consumed 10.37 trillion kWh in 2025 [²²]<br><span style="font-weight:400; opacity:.7;">2025 年用電 10.37 兆度</span></td>
    </tr>
  </tbody>
</table>

In the upper layers, the United States is quickest at turning capability into revenue. Its strength is capital: four companies spent $202 billion in a single quarter. China's strength lies further down. In 2025 it added more than 400 GW of wind and solar capacity alone. The United States added 53 GW of large-scale capacity from all sources.[²²][²⁴]

上面幾層，美國把能力變成收入的速度最快。它的強項是資本：四家公司一季的設備支出就有 2,020 億美元。中國的強項在下面。2025 年，光是風電和太陽能，中國就新增了超過 400 GW 的裝機；美國同年所有大型電源加起來，新增 53 GW。[²²][²⁴]

Their problems differ too. The United States has the best chips, but its data centers often wait in line for power. China has ample electricity and builds quickly, but advanced chips are in short supply, and the racks already in place are not yet full.

兩邊的難題也不同。美國有最好的晶片，機房卻常常要排隊等電。中國電力充裕，機房也蓋得快，但先進晶片偏緊，已經蓋好的機架也還沒用滿。

Today's competition is concentrated near the top, because chips are still expensive and whoever has the best chips and models sets the price.

今天的競爭主要發生在上面，因為晶片還很貴，誰有最好的晶片和模型，誰就能定價。

But as chips and data centers get cheaper, cost sinks. When it reaches the bottom, the contest is about the price of electricity.

但前面推過，隨著晶片和機房變便宜，成本會往下沉。沉到最後，要比的就是電價。

![Bar chart: power prices in U.S. cents per kWh are 5.2 in Inner Mongolia, 7.2 in Texas, 8.8 in Zhejiang, 9.2 for the U.S. average, 9.2 in Jiangsu and 10.3 in Virginia.](fig9-power-price.png)

<details>
<summary>中文圖</summary>

![長條圖：工業電價每度美分，內蒙古 5.2、德州 7.2、浙江 8.8、美國平均 9.2、江蘇 9.2、維吉尼亞 10.3](fig9-power-price-zh.png)

</details>

Cheap power does not follow national borders. A data center in Hohhot, Inner Mongolia, pays about 5.2 cents per kilowatt-hour delivered. Texas averages 7.2 cents and U.S. industry as a whole 9.2. But Jiangsu and Zhejiang also sit at about 8.8 to 9.2 cents, before a separate capacity charge, much the same as the U.S. average. Virginia, home to the largest concentration of data centers in the United States, pays 10.3.[²³]

便宜的電不照國界分布。內蒙古呼和浩特的資料中心，含輸配電的電價大約每度 5.2 美分；德州 7.2 美分；美國工業平均 9.2 美分。但江蘇和浙江也在 8.8 到 9.2 美分左右，還不含另計的容量費，跟美國平均差不多。維吉尼亞是美國資料中心最集中的地方，電價反而是 10.3 美分。[²³]

So who has the cheaper power? **Of these places, Inner Mongolia is cheapest and Texas is second.** One is in China and the other is in the United States. Comparing national averages would miss the point.

所以，誰的電更便宜？**在這幾個地方裡，內蒙古最便宜，德州其次。** 一個在中國，一個在美國。拿兩國的平均值相比，反而看不出重點。

What is cheap power worth today? With the current cost structure, swapping Texas electricity for Inner Mongolia's saves only 1.5% of total cost. If chips and data centers both fall 95%, the same gap in power prices saves 15%.[⁹]

便宜的電現在值多少？以今天的成本結構計算，用內蒙古的電取代德州的電，總成本只省下 1.5%。等到晶片和機房都降 95%，同樣的電價差距可以省下 15%。[⁹]

The migration has already begun. JLL reports that a grid connection in North America now takes four years or longer on average, that new projects are moving to places with ample energy and easier building, and that Texas could overtake Virginia as the world's largest data center market by 2030.[²⁵] Data centers move today to get power sooner. In time, they will move to get it cheaper.

遷移其實已經開始。根據仲量聯行（JLL）的報告，北美機房接上電網平均要等四年以上，新建案正往能源充足、容易動工的地方移動，德州可能在 2030 年前超越維吉尼亞，成為全球最大的資料中心市場。[²⁵] 現在搬家，是為了更快拿到電；將來搬家，會是為了更便宜的電。

---

## Where the price stops // 價格會停在哪裡

Back to the question at the start.

回到開頭的問題。

The next model pushes down the price of this one. Mass production pushes down the price of chips. In the end, the hardest thing left to squeeze is power. That is where the price of a token stops, and it will drift toward the places where power is cheapest.

模型的價格會被下一代壓低，晶片的價格會被量產壓低，走到最後，最難再壓的是電。詞元(Token)的價格會停在電上，而且會往電最便宜的地方靠近。

Something like this has happened before. In 1859, aluminum cost about as much as silver and was treated as a precious metal. Electrolysis arrived in 1886, and within five years the price had dropped below $1 a pound. In 1895, by local accounts, the company that would become Alcoa opened a plant beside Niagara Falls for the cheap hydropower.[²⁶] Aluminum became an ordinary material made out of electricity, and the factories followed the current.

歷史上有過類似的事。1859 年，鋁的價格和銀差不多，是貴金屬。1886 年電解法問世，價格開始崩落，五年後每磅已經不到 1 美元。根據當地的記載，1895 年，後來成為美國鋁業（Alcoa）的公司在尼加拉瀑布旁邊設廠，為的是便宜的水電。[²⁶] 鋁從此變成一種用電做出來的普通材料，廠址跟著電走。

Intelligence may be on the same road. The next time a model gets cheaper, ask where the saving came from: the model, the chip or the power. Each time the answer moves down a layer, we are one step closer to the end.

智慧或許也在走這條路。下次看到某個模型又降價，可以問一句：這次省下來的，是模型、晶片，還是電？答案每往下移一層，我們就離終點近了一步。

---

## Sources and calculations // 資料來源與計算說明

[¹] OpenRouter, [State of AI 2026](https://openrouter.ai/state-of-ai), covering December 2025 to November 2026. Its users skew toward developers and represent only part of global usage.

[²] Release dates and list prices: [models.dev](https://models.dev/), retrieved December 24, 2026.

[³] Artificial Analysis, [model leaderboard](https://artificialanalysis.ai/leaderboards/models), Intelligence Index v5.1.1, retrieved December 25, 2026. Each model at its highest reasoning setting.

[⁴] Same blended price as Part I (cache, input and output at 7:2:1) and same log-linear regression. Some points were read off the Part I chart, whose classification is kept; newly added open-source models such as DeepSeek V4 Pro, Kimi and GLM count as commodity. All frontier models (46): ÷1.29 a year, 95% interval 1.04 to 1.61, R² 0.11. With Fable and Astra set apart (40): ÷1.44, R² 0.23. With older high-priced models set apart as well (35): ÷1.26, R² 0.15. Commodity models (54, combining the Part I sample with open-source and small models released since, using current OpenRouter prices where a lab publishes none): ÷1.18 a year, 95% interval 0.81 to 1.71, R² 0.01. A flat trend cannot be ruled out, so no extrapolation is drawn. Dollar levels for the open-source average price paid are the author's conversion from OpenRouter's shares and percentage change. This is a trend extrapolation, not a forecast.

[⁵] Epoch AI, [The Plunging Price of Thought](https://epoch.ai/publications/the-plunging-price-of-thought).

[⁶] The Register, [report on Google I/O 2026](https://www.theregister.com/ai-ml/2026/05/19/google-touts-tokenmaxxing-huge-capex-and-ai-agents-at-i/o/5242983), May 19, 2026.

[⁷] Company filings with the U.S. Securities and Exchange Commission ([data.sec.gov](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)). Capital expenditure is cash paid; depreciation includes non-AI assets. Oracle figures cover the two quarters to November 30, 2026; other third-quarter figures run to September 30.

[⁸] Article republished by China's National Data Administration, [on 140 trillion daily tokens](https://www.nda.gov.cn/sjj/swdt/mtsy/0404/20260404154023260604626_pc.html) (in Chinese), April 2026.

[⁹] Author's estimate. Cost base from the GB300 example at [chrislabs.ai](https://www.chrislabs.ai/tokenomics/gpu-cost): $2.99 per GPU-hour, 2.28 kW including cooling, $0.08 per kWh, capital 71% of cost. A scenario built on a single source, useful for structure rather than precision.

[¹⁰] Our World in Data, [solar module prices](https://ourworldindata.org/grapher/solar-pv-prices) (IRENA and others, constant 2025 dollars, European market benchmark from 2010).

[¹¹] BloombergNEF, battery price surveys for [2025](https://about.bnef.com/insights/clean-transport/lithium-ion-battery-pack-prices-fall-to-108-per-kilowatt-hour-despite-rising-metal-prices-bloombergnef/) and [2026](https://about.bnef.com/insights/clean-transport/battery-pack-prices-rise-5-to-117-per-kilowatt-hour-as-storage-demand-and-policy-changes-push-up-costs-bloombergnef/). The cumulative fall from 2010 to 2025 is in [New Record Lows for Battery Prices](https://about.bnef.com/insights/clean-transport/new-record-lows-for-battery-prices/); the figure to 2026 is the author's calculation.

[¹²] TrendForce, citing Economic Daily News, [December 9, 2024](https://www.trendforce.com/news/2024/12/09/news-chinas-smic-hua-hong-reportedly-pressure-taiwan-foundries-with-an-up-to-40-discount-on-mature-nodes/). In 2026, some mature-node quotes rose about 10% as demand recovered: [TrendForce](https://www.trendforce.com/news/2026/03/13/news-chinas-no-3-foundry-nexchip-to-hike-prices-10-from-june-following-smic-as-mature-node-supply-tightens/).

[¹³] TrendForce, citing Reuters, [September 10, 2026](https://www.trendforce.com/news/2026/09/10/news-chinese-ai-chipmakers-reportedly-hike-prices-on-hbm-costs-huawei-950dt-up-as-much-as-50/).

[¹⁴] Author's calculation: 1 + 1/1.4 + 1/1.4² + 1/1.4³ + 1/1.4⁴ = 2.85; divided by 5, 57%. The first two years are 1.71 ÷ 2.85 = 60%.

[¹⁵] Author's estimate: third-quarter spending annualized, with 60% of assets depreciated over 5.5 years and 40% over 25 years, before subtracting older assets that become fully depreciated.

[¹⁶] Anthropic, PBC, Form S-1, October 2026. Gross profit is revenue less cost of revenue. Compute for free users is booked under sales and marketing, not cost of revenue.

[¹⁷] Third-quarter 2026 results from Tencent, Alibaba and Baidu, as reported in the press. Excluding prepayments for compute, Tencent's free cash flow was positive RMB 16.9 billion. Private companies are not included.

[¹⁸] Jensen Huang, [AI Is a 5-Layer Cake](https://blogs.nvidia.com/blog/ai-5-layer-cake/), NVIDIA, March 10, 2026.

[¹⁹] Epoch AI, [AI companies database](https://epoch.ai/data/ai-companies), annualized revenue for October and November 2026, mostly company statements or press reports.

[²⁰] Economic Information Daily, citing MIIT and CAICT, [August 15, 2026](https://www.jjckb.cn/20260815/8820792928e14367803cfac2ff91f1d2/c.html) (in Chinese). Data as of the end of March 2026.

[²¹] U.S. Energy Information Administration, [U.S. electricity generation in 2025](https://www.eia.gov/todayinenergy/detail.php?id=67284).

[²²] China Electricity Council data, via [Xinhua](https://app.xinhuanet.com/news/article.html?articleId=352919139da82e988e9b26e85dfc2c7a) (in Chinese).

[²³] Inner Mongolia: [Sina Finance](https://finance.sina.com.cn/wm/2026-03-22/doc-inhrwist4837036.shtml), March 2026, about RMB 0.35 per kWh. Jiangsu and Zhejiang: State Grid agency-purchase notices, November 2026 ([Jiangsu](https://energydc.cn/policy/jiangsu/2026-11/37ae3304-d366-11f1-a7f9-a21bc765dd91), [Zhejiang](https://energydc.cn/policy/zhejiang/2026-11/c0d70352-d2ce-11f1-a7f9-a21bc765dd91)), RMB 0.618 and 0.590 per kWh for 35 kV two-part users, energy charge only. United States: [EIA](https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_6_a), October 2026. Converted at RMB 6.733 to the dollar.

[²⁴] U.S. Energy Information Administration, [February 20, 2026](https://www.eia.gov/todayinenergy/detail.php?id=67205). The 53 GW covers utility-scale capacity and excludes small rooftop solar, so its scope is not identical to the Chinese figure.

[²⁵] JLL, [year-end 2025 North America data center report](https://www.jll.com/en-us/newsroom/jll-north-america-data-center-report-year-end-2025).

[²⁶] Science History Institute, [Aluminum: Common Metal, Uncommon Past](https://www.sciencehistory.org/stories/magazine/aluminum-common-metal-uncommon-past/); [Alcoa and Niagara Falls](https://niagarafallstourism.com/blog/alcoa-and-niagara-falls).

<details>
<summary>中文註解</summary>

[¹] OpenRouter，[State of AI 2026](https://openrouter.ai/state-of-ai)，涵蓋 2025 年 12 月至 2026 年 11 月。OpenRouter 的使用者偏向開發者，只代表全球用量的一部分。

[²] 模型上市日期與牌價：[models.dev](https://models.dev/)，2026 年 12 月 24 日擷取。

[³] Artificial Analysis，[模型排行榜](https://artificialanalysis.ai/leaderboards/models)，智慧指數 v5.1.1，2026 年 12 月 25 日擷取，各模型取最高推理檔。

[⁴] 沿用上一篇的混合價（快取：輸入：輸出為 7:2:1）與對數線性回歸；部分樣本由上一篇圖表讀點，分類也沿用上一篇；新加入的 DeepSeek V4 Pro、Kimi、GLM 等開源模型歸在大眾。全部旗艦（46 個）每年降到 1/1.29，95% 區間 1.04 至 1.61，R² 為 0.11；Fable 與 Astra 另計時（40 個）為 1/1.44，R² 為 0.23；新舊高價模型都另計時（35 個）為 1/1.26，R² 為 0.15。大眾模型（54 個，上一篇的樣本加上之後推出的開源與小型模型；原廠沒有公布牌價時，採用 OpenRouter 現價）每年降到 1/1.18，95% 區間 0.81 至 1.71，R² 為 0.01，統計上還不能排除持平，因此不外推。圖中開源模型實付均價的金額由作者依 OpenRouter 的占比與降幅換算。此為趨勢外推，不是預測。

[⁵] Epoch AI，[The Plunging Price of Thought](https://epoch.ai/publications/the-plunging-price-of-thought)。

[⁶] The Register，[Google I/O 2026 報導](https://www.theregister.com/ai-ml/2026/05/19/google-touts-tokenmaxxing-huge-capex-and-ai-agents-at-i/o/5242983)，2026 年 5 月 19 日。

[⁷] 各公司向美國證券交易委員會申報的財務數據（[data.sec.gov](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)）。資本支出為現金支出，折舊含非 AI 資產。Oracle 為截至 2026 年 11 月 30 日的兩季，其餘為截至 9 月 30 日的一季。自由現金流以營運現金流減資本支出計算。

[⁸] 國家數據局網站轉載，[140 萬億日均詞元調用量意味著什麼？](https://www.nda.gov.cn/sjj/swdt/mtsy/0404/20260404154023260604626_pc.html)，2026 年 4 月。

[⁹] 作者推算。成本基準取自 [chrislabs.ai](https://www.chrislabs.ai/tokenomics/gpu-cost) 的 GB300 算例：每 GPU 小時 2.99 美元，含冷卻耗電 2.28 kW，電價每度 0.08 美元，資本占 71%。屬單一來源的情境估算，用來看結構，不宜當作精確值。

[¹⁰] Our World in Data，[太陽能模組價格](https://ourworldindata.org/grapher/solar-pv-prices)（IRENA 等，2025 年美元計價，2010 年起採歐洲市場基準）。

[¹¹] BloombergNEF，[2025 年](https://about.bnef.com/insights/clean-transport/lithium-ion-battery-pack-prices-fall-to-108-per-kilowatt-hour-despite-rising-metal-prices-bloombergnef/)與 [2026 年](https://about.bnef.com/insights/clean-transport/battery-pack-prices-rise-5-to-117-per-kilowatt-hour-as-storage-demand-and-policy-changes-push-up-costs-bloombergnef/)電池價格調查；2010 至 2025 年累計降幅見 [New Record Lows for Battery Prices](https://about.bnef.com/insights/clean-transport/new-record-lows-for-battery-prices/)，2026 年的降幅由作者換算。

[¹²] TrendForce 引述《經濟日報》，[2024 年 12 月 9 日](https://www.trendforce.com/news/2024/12/09/news-chinas-smic-hua-hong-reportedly-pressure-taiwan-foundries-with-an-up-to-40-discount-on-mature-nodes/)。2026 年成熟製程因需求回升，部分報價上調約 10%（[TrendForce](https://www.trendforce.com/news/2026/03/13/news-chinas-no-3-foundry-nexchip-to-hike-prices-10-from-june-following-smic-as-mature-node-supply-tightens/)）。

[¹³] TrendForce 引述路透社，[2026 年 9 月 10 日](https://www.trendforce.com/news/2026/09/10/news-chinese-ai-chipmakers-reportedly-hike-prices-on-hbm-costs-huawei-950dt-up-as-much-as-50/)。

[¹⁴] 作者推算：1 + 1/1.4 + 1/1.4² + 1/1.4³ + 1/1.4⁴ = 2.85，除以 5 為 57%；前兩年占 1.71 ÷ 2.85 = 60%。

[¹⁵] 作者推算：以第三季支出年化，假設六成資產折舊 5.5 年、四成折舊 25 年，未扣除同期折舊完畢的舊資產。

[¹⁶] Anthropic, PBC，Form S-1，2026 年 10 月。毛利為營收減營收成本；免費用戶的算力列在行銷費用，未計入營收成本。

[¹⁷] 騰訊、阿里巴巴、百度 2026 年第三季業績公告，數字取自媒體報導。騰訊扣除算力採購預付款後，自由現金流為正 169 億人民幣。未上市公司不在統計內。

[¹⁸] Jensen Huang，[AI Is a 5-Layer Cake](https://blogs.nvidia.com/blog/ai-5-layer-cake/)，NVIDIA，2026 年 3 月 10 日。

[¹⁹] Epoch AI，[AI 公司資料庫](https://epoch.ai/data/ai-companies)，2026 年 10 至 11 月年化營收，多為公司聲明或媒體報導。

[²⁰] 《經濟參考報》引述工信部與中國信通院，[2026 年 8 月 15 日](https://www.jjckb.cn/20260815/8820792928e14367803cfac2ff91f1d2/c.html)，數據截至 2026 年 3 月底。

[²¹] 美國能源資訊局，[U.S. electricity generation in 2025](https://www.eia.gov/todayinenergy/detail.php?id=67284)。

[²²] 中國電力企業聯合會數據，[新華網](https://app.xinhuanet.com/news/article.html?articleId=352919139da82e988e9b26e85dfc2c7a)。

[²³] 內蒙古：[新浪財經](https://finance.sina.com.cn/wm/2026-03-22/doc-inhrwist4837036.shtml)，2026 年 3 月，每度約 0.35 元人民幣。江蘇、浙江：國網代理購電公告，2026 年 11 月（[江蘇](https://energydc.cn/policy/jiangsu/2026-11/37ae3304-d366-11f1-a7f9-a21bc765dd91)、[浙江](https://energydc.cn/policy/zhejiang/2026-11/c0d70352-d2ce-11f1-a7f9-a21bc765dd91)），35 千伏兩部制每度 0.618 與 0.590 元，為電度電價。美國：[EIA](https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_6_a)，2026 年 10 月。匯率以 1 美元兌 6.733 元人民幣換算。

[²⁴] 美國能源資訊局，[2026 年 2 月 20 日](https://www.eia.gov/todayinenergy/detail.php?id=67205)，2025 年新增大型（utility-scale）裝機 53 GW，不含小型屋頂太陽能，與中國的統計範圍不完全相同。

[²⁵] JLL，[2025 年底北美資料中心報告](https://www.jll.com/en-us/newsroom/jll-north-america-data-center-report-year-end-2025)。

[²⁶] Science History Institute，[Aluminum: Common Metal, Uncommon Past](https://www.sciencehistory.org/stories/magazine/aluminum-common-metal-uncommon-past/)；[Alcoa and Niagara Falls](https://niagarafallstourism.com/blog/alcoa-and-niagara-falls)。

</details>

---
*© Chung-Hao Lee. All Rights Reserved.
All content on this webpage—including but not limited to text, images, design, code, and multimedia materials—is protected under the international copyright treaties. Unauthorized reproduction, modification, distribution, public transmission, or commercial use is strictly prohibited. Legal action will be taken against infringement.* <br>
*© 李崇豪。保留所有權利。
本網頁之內容（包括但不限於文字、圖片、設計、程式碼及多媒體素材）均受國際著作權條約保護。未經書面授權，嚴禁任何形式之複製、改作、散布、公開傳輸或商業利用。侵權者將依法追訴。*
