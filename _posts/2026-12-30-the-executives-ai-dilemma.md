---
layout: post
title: "The Executive's AI Dilemma"
date: 2026-12-30
author: Peter
---

Walk into almost any established enterprise today and you will find the same contradiction. AI sits at the top of the board agenda. Budgets are approved, steering committees meet, pilots multiply. Yet the organization chart looks remarkably familiar.

The usual explanations (timid leadership, "AI literacy gaps," cultural resistance) miss the point. The decision-makers running established companies are neither slow nor naive. Most rose through the ranks over twenty or thirty years precisely because their judgment was unusually accurate. They knew which initiatives would stall, how large a team a problem required, and when a pitch was too good to be true.

That is precisely why they are trapped.

Executive intuition is not instinct in a vacuum. It is a compressed mental model of an industry's underlying **cost and scarcity function**. It tells executives what is expensive to produce, what is scarce, and how people must be organized around those constraints. For decades, veteran leaders calibrated their gut calls to those economics with remarkable precision.

Agentic AI is now changing that equation. When the economics of a decision reverse, intuition honed under the old regime can do worse than go stale. It can point you **in precisely the wrong direction**.

## Where *The Innovator's Dilemma* Leaves Off

When leaders ask how great companies miss technological shifts, they usually reach for Clayton Christensen's *The Innovator's Dilemma* (1997).

Christensen's disk-drive manufacturers frequently built the disruptive prototypes in their own labs first. They failed out of **external market rationality**: listening to their best existing customers, protecting margins, and following perfectly sensible resource-allocation rules that made small, initially inferior markets irrational to pursue.

**The Executive's AI Dilemma** is about **internal operating intuition**. It can arise even when an incumbent CEO genuinely wants to adopt agentic AI, faces no immediate revenue cannibalization, and has full board support. The organization still aims too low. Its leaders have an exquisitely calibrated sense of what it takes to get things done under conditions that are disappearing.

A closer historical parallel comes from economic historian Paul David's "The Dynamo and the Computer" (1990). The engineers running steam-powered factories had spent their careers arranging machinery across several floors around a heavy central driveshaft and a web of overhead belts. When electricity arrived, many factories replaced the steam engine with an electric motor and kept the shaft.

Rebuilding a factory took time and capital. But I think the more interesting obstacle was intuition. Ask an engineer who had spent thirty years getting power from a central shaft to every machine in the building where to put the electric motor, and he could tell you exactly where it belonged. Right where the steam engine had been.

It took a different question to get to a different factory. **If every machine had its own motor, where would you put the machines?**

Suddenly you could lay out a single-story plant in the order the work actually flowed. The constraint that had shaped the entire building had disappeared. It lived on in the instincts of the people best qualified to design the next one.

Most enterprises today are bolting an electric motor onto a steam-era driveshaft. We ask where to put AI in the organization. How often do we ask where we would put the people if we were designing the organization today?

## Coase's Equation and the New Scarcity of Knowledge Work

In 1937, Nobel laureate Ronald Coase asked in "The Nature of the Firm" why companies exist at all if markets are efficient. His answer was **transaction costs** (Coase, 1937). Finding talent, negotiating terms, and monitoring delivery on the open market is expensive. Firms have an incentive to bring work in-house when organizing it internally costs less.

Apply that same economic logic inside the firm. For decades, **skilled human cognition was scarce and expensive.** Much of the corporate pyramid made sense on those terms. Junior staff did the research and analysis, middle managers compressed context upward and translated intent downward, and committees filtered bets before committing expensive human hours.

Ajay Agrawal, Joshua Gans, and Avi Goldfarb explored the economics of cheap prediction in *Prediction Machines* (2018) and *Power and Prediction* (2022). I see two implications for a world in which agents can increasingly execute entire sequences of work.

1. **Point solutions improve tasks. System solutions change decisions.** A copilot can make an analyst faster. Redesign the process around the new cost of analysis and you may change which decisions need to go to a committee in the first place.
2. **Economic power migrates to newly scarce complements.** As drafting, coding, and synthesis become abundant, value migrates to problem framing, verification, proprietary institutional context, distribution, and accountability.

For a senior leader trained under the old equation, four everyday gut calls can quietly flip sign:

- **Exploration vs. planning.** Under the old cost function, drafting and prototyping were expensive, so you narrowed to one option via committees before building. Where prototypes are cheap, you can build several before choosing. **Selection, verification, and integration** become the bottleneck.
- **Scale and hierarchy.** Under the old cost function, output often scaled with headcount, requiring middle layers to compress and route context. When a small team with agents can do its own synthesis, a management layer that merely relays information becomes a source of delay.
- **Software and context.** Under the old cost function, custom workflows were too costly, so you bought generic SaaS and adapted humans to it. As building custom workflows gets cheaper, the moat shifts to **proprietary context**, clean permissions, and feedback loops.
- **Change cadence.** Under the old cost function, you ran a finite rollout (ERP, cloud), trained staff, and settled into a new steady state. When agent capabilities shift quarterly, the assumptions behind the new operating model can expire before the rollout ends.

Generating ten plausible answers is cheap. Standing behind one of them can still be very expensive. I suspect this is where many of the most enthusiastic predictions about AI get the economics wrong.

## The Double Lock and the Experience Paradox

If this were purely a cognitive blind spot, an executive workshop would fix it. It won't, because cognition locks directly into incentives. In the traditional corporate pyramid, a senior manager's compensation and authority often scale with headcount and budget. Redesigning a 150-person department into a 25-person agent-orchestrated unit looks like voluntary self-demotion. The savings accrue to the company. The loss of standing is personal.

Does that mean veteran executives are obsolete and AI-native founders will automatically sweep them away?

The same economic shift that erodes legacy *operating* intuition simultaneously **raises** the value of hard-won *domain* judgment. When generating ten plausible strategies or ten thousand lines of code takes minutes, the binding constraint is knowing what actually works in production, what breaks under regulatory or customer stress, and how to separate a slick demo from a dependable enterprise system. Incumbents also own the other newly scarce complements: customer trust, distribution, regulatory standing, balance sheets that absorb liability, and decades of proprietary operational context.

The mistake is treating experience as a single monolith. Senior leaders carry two very different assets:

- **Domain judgment:** Understanding customers, industry physics, edge cases, risk, and what "good" actually looks like. *This is appreciating.*
- **Operating-model intuition:** Gut instincts about headcount, handoffs, prototype costs, and how hierarchies route information. *This is depreciating fast.*

Incumbents do not lose because their leaders know too much. They lose when their leaders mistake operating habits for domain wisdom.

## Four Moves to Break the Dilemma

Escaping the Executive's AI Dilemma requires deliberately severing legacy operating intuition from legacy incentives:

1. **Recalibrate your cost function first-hand.** Take a real problem you recently assigned to a team. Estimate the effort involved, then work through it with an agent. Keep the clock running until you would sign your name to the result.
2. **Carve out end-to-end workflows, not "pilots."** Apply Christensen's structural remedy internally. Do not ask a department head whose status depends on 150 seats to shrink their own org incrementally. Ring-fence one end-to-end workflow such as customer onboarding with a small team empowered to rebuild it from zero around agents, judged on unit economics and cycle time rather than "AI usage."
3. **Pair domain experts with AI-native builders.** Put experienced practitioners who know where things break in the same room as builders who have no attachment to how the workflow used to be staffed. The domain experts define quality, set the guardrails, and stop fragile demos from reaching customers. The builders decide how the work gets decomposed and orchestrated, and stop the team from rebuilding the old pyramid in software.
4. **Re-price what earns status.** As long as prestige and pay track headcount managed, rational leaders will defend the pyramid. Reward improvements in margin, quality, and cycle time after accounting for verification and rework. A manager who makes a large department unnecessary should have a credible path to greater responsibility.

The steam-era factory owners of 1895 were not fools. They were masters of an economic equation that worked for a century, right up until it stopped being true.

The dividing line of the next decade will not run cleanly between incumbents and startups. It will run between leaders who treat their instincts as indivisible, and leaders clear-eyed enough to protect twenty years of domain judgment while ruthlessly retiring twenty years of operating-model intuition.

---

## References

- Agrawal, A., Gans, J., & Goldfarb, A. (2018). *Prediction Machines: The Simple Economics of Artificial Intelligence.* Boston: Harvard Business Review Press.
- Agrawal, A., Gans, J., & Goldfarb, A. (2022). *Power and Prediction: The Disruptive Economics of Artificial Intelligence.* Boston: Harvard Business Review Press.
- Christensen, C. M. (1997). *The Innovator's Dilemma: When New Technologies Cause Great Firms to Fail.* Boston: Harvard Business School Press.
- Coase, R. H. (1937). "The Nature of the Firm." *Economica*, New Series, 4(16), 386–405.
- David, P. A. (1990). "The Dynamo and the Computer: An Historical Perspective on the Modern Productivity Paradox." *The American Economic Review*, 80(2), 355–361.
