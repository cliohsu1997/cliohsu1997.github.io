# Herding under Imperfect Information — Full Script (Final)
**City University of Macau · ~20 minutes · English ＋ 中文（对照）**

Key terms / 关键术语：**\(G/B\)** = true state 真实状态（好吃/不好吃）; **\(g/b\)** = private signal 私人信号; **Line up / Drop** = action 行动（排队/离开）; **information cascade** = 信息级联（信息瀑布）; **herding** = 羊群效应; **Bayesian updating** = 贝叶斯更新.

---

## 1 · Opening 开场 · 第1页

大家好，我是香港科技大学的徐可正。今天想跟大家聊一个现象：从众，也叫羊群效应。每个人一定都经历过，但可能没有仔细想过。羊群效应指的是，人在不确定、或者信息不够的时候，会倾向于跟着前人做一样的决定。

这里有一个很重要的点。你看得到前面的人做了什么决定，于是从他们的决定里推断，他们手里有什么样的信息。你会把这些推断出来的信息，和自己独有的、私人的信息合在一起，再做决定。你做出的决定，后面的人也能看见，他们又会用它来推断你手里有什么样的信息。

从众这个词听起来不太好。它好像是说，前面的人做错了，你就跟在后面，做了同样的错事，没有去纠正他们。可我们也会听到另一个词，叫群众的智慧。同样是大家一起做决定，为什么一个会得出比较不好的结果，叫从众，另一个却叫群众的智慧？接下来我用一个例子说明：差别在于，一个是让大家同时做决定，一个是让大家一个一个做决定。

现在假设你的朋友 Alice 最近刚谈恋爱，她开始问你和另外两个闺蜜：她应不应该嫁。闺蜜 A 说，当然应该嫁，这个男的高富帅，每次出去吃饭都是他请客，吃饭的时候还会帮你倒茶，多贴心。第二个闺蜜说，当然应该嫁，你每次出远门，他都会在机场等你两个小时来接机。现在轮到你了。你听到前面两个姐妹都给了这么好的反馈。这时候，就算你上个礼拜看见这个男的跟别的女生牵手逛街，你也可能想：那是不是他妹妹？于是你也给了一个好的反馈。Alice 收到三个好的反馈，眼睛冒星星，觉得这是千年不遇的好男人，绝对应该嫁。

同样的情形，如果 Alice 一个一个私下问你们，结果可能完全不同。为什么呢？因为你的回答不会被前面两个人的话影响。她先问前面两个闺蜜，她们当然说，这是一个非常好的男人。轮到你的时候，你没有听到她们的建议，所以你大概率会把这个男的跟别的女生逛街这件事，原原本本地告诉 Alice。在这种情况下，Alice 大概率可以避开这个雷。

我想用这个例子说明：群众的智慧，通常发生在大家同时做决定的时候；如果决定是一个一个接着来的，就更可能发生所谓的从众。

---

## 2 · Examples 例子 · 第2页

同样的事情，其实每天都在我们身边发生。

第一个，玛嘉烈蛋挞是澳门一家非常有名的蛋挞，就在新马路旁边的小巷子里，门口永远排着很长的队。我有一次经过，从橱窗里看，这些蛋挞跟肯德基的好像也没什么差别，肯德基里面还有麻薯，说不定更好吃。但我还是狠下心排了二十分钟。一吃，非常一般，可能比肯德基还油。我明明觉得一般，为什么还要去排队？因为我看到前面已经排了大概二三十个人。我从他们的行为里推断，这个蛋挞很好吃。这个信号压过了我自己的判断，所以我跟着排了。

第二个，英伟达前阵子那波暴跌。我希望大家都躲过了，但我没有躲过。传言是说，老黄的小三黄乐是间谍。可你想想，当你卖的时候，AI 的需求、财报、业绩指引，这些有变吗？好像没有。那你为什么卖呢？可能是第一批人先卖了，价格一跌。你看到价格跌，心里就慌：其他人是不是知道什么我不知道的事？或者，我是不是低估了黄仁勋离职对英伟达的影响？于是你也跟着卖。你一旦卖，价格就跌得更多。后面的人看到价格跌得更多，就更心慌，也跟着卖。这个下跌的趋势就不断地强化自己。

第三个，银行挤兑。你听到一个传言，说某家银行要破产了。你可能不信。可你走到银行门口，看见一群人在排队取钱，你就会想：这么多人在排队，他们是不是知道点什么？于是你也去排。每多一个人排队，队伍就看起来更吓人。后面的人看到这么长的队伍，就越觉得银行要破产的传言可能是真的。所以，哪怕一开始传言是假的，挤兑本身也会把银行拖垮。

最后是一个同学们都很熟悉的：抄作业。通常是最厉害的同学先把作业写完。假设班里的第一名先写完了，但他没有注意到老师设的陷阱，答案是错的。第二名也写完了，同样没注意到陷阱。他跟第一名一比，一模一样，信心大增。后来第三个人看到第一名和第二名写的作业，居然跟自己的不一样。哪怕第三名写的是对的，他看到前面两个那么厉害的人跟他写的不一样，心里就虚了，最后还是改成了跟他们一样的错误答案。

我讲这几个例子，是想说这些其实都是同一件事。对每一个人来讲，这么做都是理性的；对整个群体来讲，却不一定是好事。我看见别人排队，我就跟着排；我看见价格跌，心里发慌，我就跟着卖；我看见别人取钱，就觉得银行真的要破产了，我也去取。谁都会这么想。但问题是：当前面的人做错的时候，你会从他们做错的行为里推断出错误的信息。一旦这个错误的信息盖过了你自己的判断，你也会跟着做错误的行为。而这个错误的行为又变成了后面的人的线索，后面的人怎么做，又变成了更后面的人的线索。这样一层一层传下去，错误就不断地加强，离真正该做的事越来越远。

---

## 3 · Setup 设定（~1.5 min）

**EN:** “Okay, let's simplify. One restaurant. The true state is either Good or Bad — one half each, to start. People show up one at a time. Each person gets a private signal, \(g\) or \(b\), and that signal is 70% accurate. So: the probability of \(g\) given \(G\) is 0.7; the probability of \(b\) given \(G\) is 0.3; the probability of \(g\) given \(B\) is 0.3; and the probability of \(b\) given \(B\) is 0.7.

Here's the key assumption: given the state, the signals are conditionally independent. In plain English — once you know whether the restaurant is Good or Bad, the signal A gets has nothing to do with the signal B gets. They only look related because the signals everyone receives are based on the same restaurant.

And the actions? Just two: Line up or Drop. The rule is simple: if the probability of Good is above one half, Line up; below one half, Drop; exactly one half, flip a coin — each with probability one half. Our goal is to follow Person 1, Person 2, and Person 3 — and watch Person 3 throw away his own signal.”

**中：** 「我们先把场景简化。只有一家餐厅，真实状态要么是“好吃”，要么是“不好吃”，事先各有一半概率。人一个一个地来，每个人都会拿到一个私人信号：\(g\) 或者 \(b\)，准确率七成。也就是说：餐厅真的好吃时，七成的人拿到 \(g\)；餐厅真的不好吃时，七成的人拿到 \(b\)。

这里有个关键假设：给定真实状态，每个人拿到的信号之间是条件独立的。说人话就是——餐厅到底好吃还是不好吃一旦定下来，A 拿到什么信号，不会影响 B 拿到什么信号；它们看上去相关，只是因为大家收到的信号都是根据同一家餐厅。

每个人只有两个动作：排队，或者离开。规则很简单：觉得“好吃”的概率大于一半，就排队；小于一半，就离开；正好一半，就抛硬币，各一半概率。接下来，我们跟着前三个人走一遍，重点看第三个人：他为什么会在决策时把自己的信号压过去。」

---

## 4 · Person 1 第一个人（~2 min）

**EN:** “Here's the picture: area equals probability. The left half is \(G\), the right half is \(B\). And the \(g\) regions cover 70% of the Good side and 30% of the Bad side.

Person 1 has only his own signal \(g\). By Bayes' rule, the probability of \(G\) given \(g\) is just the Good slice over the whole \(g\) area — \(0.35\) over \(0.35+0.15\), which comes out to \(0.7\). That's above one half — so he Lines up. And remember: everyone else only sees his action, not his raw signal.”

**中：** 「先看这张图：面积就是概率。左半边是 \(G\)，右半边是 \(B\)；而 \(g\) 这块区域，盖住了“好吃”那边的七成、“不好吃”那边的三成。

第一个人手上只有自己的信号 \(g\)。用贝叶斯规则来算：\(\Pr(G\mid g)\) 就是 \(g\) 这块区域里属于“好吃”那部分的占比——\(0.35\) 除以 \(0.35+0.15\)，等于 \(0.7\)。大于二分之一，所以他去排队。记住：后面的人只看得见他的行动，看不见他拿到的信号。」

---

## 5 · Person 2 第二个人（~2 min）

**EN:** “Person 2 sees Person 1 line up — which tells him \(s_1=g\). Now there are two cases.

Case one: Person 2 also gets \(s_2=g\). Two good clues — posterior above one half — so he Lines up.

Case two: Person 2 gets \(s_2=b\). Now it's one good clue against one bad clue, equally strong. The joint probability under \(G\) is \(0.7\times 0.3=0.21\); under \(B\) it's \(0.3\times 0.7=0.21\) — that's conditional independence at work. Equal, so the posterior is exactly one half. He's indifferent — Line up or Drop, one half each.”

**中：** 「第二个人看到第一个人排了队——这等于告诉他 \(s_1=g\)。分两种情形。

第一种：如果他自己也拿到 \(s_2=g\)，两条正面线索，事后概率大于一半，直接排队。

第二种：如果他拿到 \(s_2=b\)，那就是一条正面线索配一条负面线索，力道一样大。算一下：在 \(G\) 之下，联合概率是 \(0.7\times 0.3=0.21\)，在 \(B\) 之下是 \(0.3\times 0.7=0.21\)——这正是条件独立在起作用。两边一样，所以事后概率正好是二分之一。他排不排都行——排队或离开各一半概率。」

---

## 6 · Person 3 — set up Bayes 写出事后概率（~2 min）

**EN:** “Now here's the story. Two people are already lining up in front of me, and I draw a bad signal \(b\). Do I stay, or do I leave? That all depends on the probability of \(G\) given \(\mathrm{LU},\mathrm{LU},b\).

So let's write Bayes' rule with the actions and my signal. Numerator: the probability of \(\mathrm{LU},\mathrm{LU},b\) given \(G\), times the prior. Denominator: that same term, plus the matching one under \(B\).

And here's the important warning: don't just swap 'Line up' for \(g\). Line up is an action; \(g\) is a signal. Remember — Person 2 sometimes lines up even with \(b\). So next we need two conditional probabilities: the probability of \(\mathrm{LU},\mathrm{LU},b\) given \(G\), and the same given \(B\).”

**中：** 「现在进入正题：前面已经有两个人排上了队，而我自己拿到的是负面信号 \(b\)。我是该跟着排，还是转身走？这取决于 \(\Pr(G\mid \mathrm{LU},\mathrm{LU},b)\)。

用贝叶斯公式时，条件要写成“前面的行动加上我的信号”：分子是 \(\Pr(\mathrm{LU},\mathrm{LU},b\mid G)\Pr(G)\)，分母是这一项再加上 \(B\) 之下同样的一项。

这里要特别注意：不能把“排队”直接当成 \(g\)。排队是行动，\(g\) 是信号——第二个人就算拿到 \(b\)，也有可能去排队。所以接下来要算的，是 \(\Pr(\mathrm{LU},\mathrm{LU},b\mid G)\) 和 \(\Pr(\mathrm{LU},\mathrm{LU},b\mid B)\) 这两个条件概率。」

---

## 7 · Person 3 — conditional probabilities 条件概率（~2.5 min）

**EN:** “Why can we split it into a product? Because the earlier Line-ups depend only on \(s_1\) and \(s_2\). Given the state, those signals are independent of Person 3's \(b\). So \(b\) is conditionally independent of the two Line-ups: the probability of \((\mathrm{LU},\mathrm{LU},b)\) equals the probability of \((\mathrm{LU},\mathrm{LU})\) times the probability of \(b\).

Under \(G\): Person 1 lines up only if \(s_1=g\), probability 0.7. Given that, Person 2 lines up for sure if \(s_2=g\) — probability 0.7 — or with probability one half if \(s_2=b\) — probability 0.3. So we get \(0.7(0.7+0.3\cdot\tfrac12)=0.595\). Multiply by the probability of \(b\) given \(G\), which is 0.3, and we get \(0.1785\).

Under \(B\): same logic, with the probabilities flipped. Person 1 lines up only if \(s_1=g\), probability 0.3. Person 2 lines up for sure if \(s_2=g\) — 0.3 — or half the time if \(s_2=b\) — 0.7. That gives \(0.195\). Multiply by the probability of \(b\) given \(B\), which is 0.7, and we get \(0.1365\).”

**中：** 「为什么可以拆成两个概率相乘？因为前面两个人排不排队，只取决于 \(s_1\) 和 \(s_2\)。给定状态之后，这两个信号与第三个人的 \(b\) 彼此独立，所以 \(b\) 与“两人排队”这一事件条件独立：联合概率等于“两人排队”的概率乘上 \(b\) 的概率。

在 \(G\) 之下：第一个人只有拿到 \(s_1=g\) 才会排，概率是 \(0.7\)。在这个前提下，第二个人拿到 \(s_2=g\)（概率 \(0.7\)）一定会排；拿到 \(s_2=b\)（概率 \(0.3\)）则以一半概率排。合起来是 \(0.7(0.7+0.3\cdot\tfrac12)=0.595\)，再乘上 \(\Pr(b\mid G)=0.3\)，得到 \(0.1785\)。

在 \(B\) 之下：逻辑一样，只是信号概率对调——第一个人只有 \(s_1=g\) 才排（概率 \(0.3\)）；第二个人 \(s_2=g\)（\(0.3\)）必排、\(s_2=b\)（\(0.7\)）则以一半概率排。算出来是 \(0.195\)，乘上 \(\Pr(b\mid B)=0.7\)，得到 \(0.1365\)。」

---

## 8 · Person 3 — combine, decide, and why he "discards" his signal 合并决定并解释为何丢掉信号（~3.5 min）

**EN:** “The priors are equal, so we just plug in: \(0.1785\cdot\tfrac12\) over \(0.1785\cdot\tfrac12+0.1365\cdot\tfrac12\). That comes out to about 0.57 — above one half.

So Person 3 still lines up. He discards his own bad signal — the information in the previous players' actions outweighs his private signal. But let's slow down here, because this is the key step — and 'discards' doesn't mean he literally forgets it.

Person 3 draws \(b\). If he were alone — no other information — what would he do? With only \(b\), the probability of Good is 0.3. Below one half — so he'd drop. His own signal says: leave.

But he's not alone. He sees two people line up. And on the slide you can see what those two Line-ups alone would tell him: \(\Pr(G\mid \mathrm{LU},\mathrm{LU})=0.595/(0.595+0.195)\approx 0.75\). That's strong evidence for Good.

So put the three numbers side by side. His private signal alone: 0.3 — he'd leave. The two Line-ups alone: 0.75 — he'd line up. Both together: 0.57 — still above one half, so he lines up.

And here's the subtle point: he doesn't delete \(b\) from his mind. \(b\) does pull his belief down — from 0.75 to 0.57. But 0.57 is still above one half, so his action looks exactly the same as if he'd ignored \(b\). That's what we mean by 'discarding his own signal': he overrides it in his decision.

And that's why this is the start of the information cascade. Person 3's line-up no longer reveals a good private signal. It reveals something weaker: 'I saw two line-ups, and even my bad signal wasn't enough to make me leave.' To Person 4, that looks like one more confirmation. The public record becomes less and less informative — and the early error keeps getting passed down.”

**中：** 「先验一样，直接代进去：\(0.1785\cdot\tfrac12\) 除以 \(0.1785\cdot\tfrac12+0.1365\cdot\tfrac12\)，大约是 \(0.57\)——大于二分之一。

所以第三个人还是去排队。他把自己那个负面信号压过去了：从前两个人行动里推出来的信息，盖过了他的私人信号。不过这里我们慢一点，因为这是关键的一步；而且“丢掉”并不是说他真的把信号忘了。

第三个人拿到的是负面信号 \(b\)。要是他一个人、没有别的信息，他会怎么做？只有 \(b\) 的时候，餐厅“好吃”的概率是 \(0.3\)，低于一半，那他应该走。他自己的信号分明是叫他走的。

但他不是一个人。他看到前面两个人都在排队。幻灯片上可以看到，光凭这两个排队，他判断“好吃”的概率是 \(\Pr(G\mid \mathrm{LU},\mathrm{LU})=0.595/(0.595+0.195)\approx 0.75\)——这是很强的“好吃”的证据。

现在把三个数摆在一起：只有私人信号，是 \(0.3\)——他会走；只看两个排队，是 \(0.75\)——他会排；两者加在一起，是 \(0.57\)——仍然大于一半，所以还是排。

这里有个很细、但很重要的点：他并不是真的把 \(b\) 从脑子里删掉。\(b\) 确实把他的信念拉低了——从 \(0.75\) 拉到 \(0.57\)。但 \(0.57\) 仍然大于一半，所以他的行动看起来就像完全忽略了自己的信号。这就是我们说的“丢掉自己的信号”：不是信念上完全不算它，而是在决策上把它压了过去。

这也正是信息级联的起点。第三个人的排队，已经不再透露“我拿到了一个好信号”。它透露的是更弱的东西：“我看到两个人排队，连我自己那个负面信号都没能让我走。”在第四个人眼里，这又像是一次确认。公共记录变得越来越没有信息量，最早的那点错误，就这样一路传了下去。」

---

## 9 · Takeaways 结语（~2 min）

**EN:** “So here's the takeaway. Whether private signals can be successfully aggregated depends on whether the choices are made simultaneously or sequentially.

When the choice is simultaneous, everyone can use their own private signal. And when the public decision depends on each person's private decision, it effectively uses all the private signals available. So information can be successfully aggregated.

On the other hand, if people make choices one after another, early actions become public clues. If a public clue is so strong that it dominates your private signal, following the crowd can be rational for each person, but bad for the group.

Finally, two questions. Does herding become easier or harder when the private signal becomes more precise? Harder. When the signal becomes more precise, you rely more on your private signal and less on the public history, so a cascade is less likely.

Second: to prevent herding, should we let the people with more information speak first? If we do, everyone puts more weight on the public history, and that is not optimal. To prevent herding, the person with the most information should speak last. In a meeting, the boss usually makes the concluding remarks last. If the boss spoke first, everyone would just follow the boss's opinion.”

**中：** 「所以结论是：私人信号能不能被成功汇总，取决于大家是同时做决定，还是一个接一个做决定。

如果是同时做决定，每个人都可以用上自己的私人信号。而公开的决定又取决于每个人的私人决定，也就等于用上了所有能用的私人信号。信息就可以被成功汇总。

反过来，如果大家一个接一个做决定，早期的行动就变成了公开线索。一旦公开线索强到盖过你自己的私人信号，跟风对每个人都可以是理性的，对整个群体却是坏事。

最后问两个问题。私人信号变得更精确时，从众会更容易，还是更难？更难。信号更精确时，你会更依赖自己的私人信号，而不是公共历史，所以级联更不容易发生。

第二个：为了防止从众，该不该让信息更多的人先说？如果让他们先说，后面的人就会更看重公共历史，这并不是最优的。为了防止从众，信息最多的人应该最后说。开会的时候，老板通常最后做总结。如果老板第一个开口，大家就只会跟着老板的意见走。」
