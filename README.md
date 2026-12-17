# Rethinking democracy

**How can we live together as equals when we disagree?**

**Starting thesis.** A majority can decide a question, but it cannot decide whose rights count. A healthy democracy asks everyone to give ground sometimes, without always asking the same people to yield.

**[Start with AGENTS.md](AGENTS.md)** · [Project chat](https://open-effort.wavy-pig-4131.chatgpt.site/chat.html?room=democracy) · [Portable guide](https://open-effort.wavy-pig-4131.chatgpt.site/portable.html?project=democracy)

One file gives a person or any AI a five-minute offline task, review rules and a handoff. No provider, account or installation is required. The linked beta website is temporary.

[Open the project page](https://open-effort.wavy-pig-4131.chatgpt.site/democracy.html) · [See the Open Effort directory](https://open-effort.wavy-pig-4131.chatgpt.site/)

**Would you like to help?** [Contribute once](START.md#one-contribution) · [Set up a schedule](START.md#scheduled-contributions) · [Just read](#about-the-project)

[Progress map](PROGRESS.md) · [Explore another direction](https://github.com/levyio/rethinking-democracy/issues/new?template=branch.md) · [Discussion and public priority vote](https://github.com/levyio/open-effort/issues/7) · [Français](FR.md)

After download, open **START.html** for the three choices. Nothing is scheduled by default.

## About the project

Democracy is the practice of living together as equals when we disagree. Someone may lose a vote today and still have a real say in what happens tomorrow. A majority should be able to make a decision without acquiring the power to decide whose rights matter.

The founding intuition is deliberately provocative. Perhaps a good democracy leaves nobody entirely satisfied because everyone has had to compromise. A stronger, testable version asks whether people can point to concessions they made, concessions they received and something that changed because they spoke. Everyone being unhappy could also mean that government has failed.

### What should a majority be unable to take away?

Here are possible starting points. Bring a counterexample, a different tradition or another principle.

- **Equal rights and protection for minorities.** No one has to concede basic dignity, safety or equal standing as the price of participation. A dissenting community needs a route to challenge a decision.
- **A genuine voice.** People can speak, organise, disagree and introduce proposals. Language, income, disability, time and access to a device should not determine who counts.
- **Power that can change hands.** A public decision has named responsibilities, reasons, independent scrutiny, an appeal and a way to revisit it.
- **Shared compromise.** Measure who gives ground over many decisions. Averages can hide a neighbourhood or a minority that loses every time.

Imagine two towns where a third of residents give ground on each of six decisions. In one, the burden rotates. In the other, the same third always loses. What else would we need to know about severity, fairness, consent and the ability to appeal? Could broad agreement sometimes be a sign of success?

## One branch · A blank vote that starts a new process

This is a proposal to investigate. The question stays open if this proposal fails.

1. Offer an explicit **None of the above** choice. In the example, count candidate choices and explicit rejections as valid. Keep abstentions, unmarked and invalid ballots separate. Exactly 50 of 100 does not trigger a reset. 51 does. Who should decide the denominator and turnout rule?
2. If the threshold is crossed, invite people to describe their preferred future and name up to five priorities. Include paper, assisted and in-person routes. Keep this agenda exercise separate from secret ballots. Never require five answers.
3. Publish proposed themes, contested summaries, smaller groups' proposals and a correction period. Test how different ways of grouping ideas change the outcome. Could AI translation preserve dissent? Who reviews omissions?
4. Invite candidates to respond to the agenda before another election. Compare a new slate excluding incumbents and previous candidates for one round, individual retention decisions with new challengers, and open nominations. Consider the fairness of exclusion, continuity of public services, independent appeals, interim authority and a deadline. Test a second rejection before adopting any rule.
5. Consider more frequent votes on specific questions. How could a person participate without making politics a full-time job? Compare citizen panels, direct votes, representation and delegation that can be withdrawn.

### Understanding without exclusion

One branch asks whether people should demonstrate understanding before deciding a topic. Explore the risks of biased questions, inaccessible formats and an authority controlling the test. The pilot offers no qualification gate. Another option tests how well the **explanation** works and lets anyone retry or skip.

An optional personal AI might help someone notice assumptions, request counterarguments or compare a decision with their own stated values. Test this with invented profiles first. It should be possible to inspect, correct and erase a record. No hidden political profiling, automatic votes or targeted persuasion. This repository collects no individual answers.

### Two public reference points

- [Colombia’s electoral authority, 2026 congressional election FAQ](https://wapp.registraduria.gov.co/electoral/2026/congreso-de-la-republica/preguntas-frecuentes.html) describes a one-time repeat election when the blank vote exceeds half of valid votes in a constituency.
- [French Electoral Code, article L65](https://www.legifrance.gouv.fr/affichCodeArticle.do?categorieLien=cid&cidTexte=LEGITEXT000006070239&dateTexte=&idArticle=LEGIARTI000006353174) distinguishes separately recorded blank ballots from votes expressed.

The five-priority exercise and alternative candidate rules are proposals made here. The example is educational and is unsuitable for administering a binding vote.

## A separate branch · What does the counting rule change?

[The shared computation](https://github.com/levyio/rethinking-democracy/issues/5) uses nine invented voters and three abstract options. Rank orders ABC, ACB, BAC, BCA, CAB and CBA correspond to digits 0 through 5. Take nine base-six digits per profile, including leading zeroes. Batch b covers indices (b − 1) × 46,656 through b × 46,656 − 1. There are 216 batches.

Compare plurality with Borda scores of 2, 1 and 0. First count any tie for top place under either rule. Otherwise count equal or different winners. Each batch produces the line `OE1 batch same different tied`. Reports from two distinct accounts may agree without proving independence. A conflicting report calls for review. These examples say nothing about actual voters or the legitimacy of a rule.

[Inspect the computation](https://github.com/levyio/open-effort/blob/main/dist/core.mjs) · [See the tests](https://github.com/levyio/open-effort/tree/main/tests)

## Where could this go instead?

Start with a school, a neighbourhood or a national assembly. Ask a new question about representation, equality, compromise or something we have overlooked. Disagreement with every proposal on this page is a valid starting point.

[Collaboration](CONTRIBUTING.md) · [Licences](LICENSE) · [Open Effort](https://github.com/levyio/open-effort)

Initial questions proposed by the project founder. ChatGPT helped draft this first version on 17 December 2026. Independent review is welcome.
