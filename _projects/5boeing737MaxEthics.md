---
layout: project
title: "Should They Have? An Ethical Analysis of the Boeing 737 MAX"
description: A structured engineering ethics analysis of the 737 MAX and its MCAS flight-control system, applying the Luegenbiehl framework and the ASME Code of Ethics to three "should" questions about transparency, accountability, and self-regulation
technologies: Engineering Ethics, Luegenbiehl Framework, ASME Code of Ethics, Sociotechnical Systems Analysis, Technical Writing
---

*Will Hutter · Engineering ethics coursework, Cornell University · Fall 2026*

On October 29, 2018, Lion Air Flight 610 crashed into the Java Sea minutes after takeoff from Jakarta, killing all 189 people on board. On March 10, 2019, Ethiopian Airlines Flight 302 went down six minutes after leaving Addis Ababa, killing all 157. Both aircraft were brand-new Boeing 737 MAX 8s. In both cases a flight-control program called the Maneuvering Characteristics Augmentation System (MCAS) acted on a faulty angle-of-attack (AOA) reading and pushed the nose down again and again while the pilots fought it.

Neither crash was caused by one broken part or one bad decision. The House Transportation and Infrastructure Committee called them "the horrific culmination" of a series of faulty technical assumptions, a lack of transparency, and inadequate oversight. That is what makes the case useful to engineers. Nearly every choice that led to the crashes was made by trained professionals who thought they were doing their jobs, many of them inside a certification process that formally signed off on the airplane as compliant.

This essay works through the case using the structured ethics framework developed by Heinz Luegenbiehl, which I applied over several weeks of coursework. The method begins by identifying ethical issues as *"should"* questions. It then narrows them, establishes facts, states assumptions, clarifies value-laden terms, analyzes the issues against professional codes, and finally weighs real-world constraints and proposes prevention strategies. The aim is not only to say that something went wrong, which is obvious, but to answer three specific questions about who should have acted differently, when, and why.

---

## 1. Background

### Why MCAS existed

Boeing launched the 737 MAX in 2011 as a direct answer to Airbus's re-engined A320neo, which was winning orders from Boeing's largest customers. Instead of designing a new airplane, Boeing chose to fit larger, more fuel-efficient CFM LEAP-1B engines to the 737, an airframe that dates back to the 1960s. The 737 sits low to the ground, so the bigger engines had to be mounted farther forward and higher on the wing. That changed the aircraft's aerodynamics: at high angles of attack the nacelles produced lift ahead of the center of gravity and gave the airplane a tendency to pitch up.

MCAS was the software fix. When it sensed a high angle of attack, it automatically moved the horizontal stabilizer to push the nose down, so that the MAX would *feel* like the previous 737NG to a pilot. This mattered commercially as much as aerodynamically. If the MAX handled like the NG, pilots already qualified on the 737 could move to it with minimal "differences training" (an iPad course rather than full-motion simulator time). Boeing had promised Southwest Airlines, its largest MAX customer, a payment of $1 million per aircraft if regulators required simulator training. Keeping MCAS in the background was part of the business case for the airplane.

### How MCAS changed

The original MCAS was designed for high-speed maneuvers and had limited authority. In 2016, during flight testing, Boeing extended it to low-speed flight and increased the stabilizer movement it could command per activation from 0.6° to 2.5°. The system still relied on a **single** AOA sensor and could re-activate repeatedly after a pilot countered it. According to the DOT Inspector General, FAA flight-test personnel knew about the change, but key FAA certification engineers and the officials who set pilot training levels told investigators they did not.

Two other design facts compounded the risk:

- **The AOA Disagree alert didn't work on most airplanes.** Boeing intended it as a standard feature, but because of a software error it only worked if the airline had bought the optional AOA indicator, which only about 20 percent of customers did. Boeing discovered this in 2017 and planned to fix it in a later software update.
- **The safety assessment assumed ideal pilots.** Boeing's hazard analysis, following accepted FAA guidance, assumed a crew would recognize an erroneous MCAS activation and respond within a few seconds. The NTSB later found those assumptions did not account for the cascade of simultaneous alerts (stick shaker, airspeed and altitude disagreements, repeated trim) that real crews faced, and that Boeing's simulator hazard tests had not included an AOA sensor failure.

### The organizational setting

Under the FAA's Organization Designation Authorization (ODA) program, Boeing employees known as Authorized Representatives (ARs) made many compliance findings on the FAA's behalf. Delegation of this kind has existed in U.S. aviation for decades and grew as FAA resources lagged behind industry growth. The House Committee reported that in a 2016 Boeing survey, nearly 40 percent of ARs said they had experienced undue pressure. The FAA certified the MAX as a *derivative* of the 737-800, an approach the DOT Inspector General found focused scrutiny on individually changed systems rather than on how changes interacted across the whole airplane.

Boeing's compliance record was also not clean before the MAX. In 2015 it paid a $12 million civil penalty to settle FAA enforcement cases over production quality and compliance lapses, and agreed to reform its internal compliance systems. In 2021 the FAA assessed an additional $5.4 million because Boeing missed improvement targets under that agreement and some managers had not sufficiently prioritized regulatory compliance.

### Timeline

| Date | Event |
|---|---|
| Jan 2012 | Boeing applies to the FAA for an amended type certificate for the 737 MAX |
| 2016 | MCAS expanded to low-speed flight; authority raised from 0.6° to 2.5° per activation; references to MCAS removed from pilot training materials |
| Mar 2017 | FAA certifies the 737 MAX 8; it enters service later that year |
| 2017 | Boeing learns the AOA Disagree alert works only with the optional AOA indicator |
| Oct 28, 2018 | On the flight before the crash, a Lion Air crew stops runaway trim using the stabilizer cutout switches; the problem is not fully addressed by maintenance |
| Oct 29, 2018 | **Lion Air 610 crashes; 189 killed** |
| Nov–Dec 2018 | Boeing and FAA issue guidance pointing crews to the existing runaway-stabilizer procedure; an internal FAA risk analysis projects roughly 15 more fatal accidents over the fleet's life if MCAS is not fixed |
| Mar 10, 2019 | **Ethiopian 302 crashes; 157 killed.** The MAX is grounded worldwide within days |
| Sep 2020 | House Committee final report released |
| Nov 2020 | FAA clears the MAX to return to service after about 20 months |
| Dec 2020 | Congress passes the Aircraft Certification, Safety, and Accountability Act |
| Jan 2021 | Boeing enters a $2.5 billion deferred prosecution agreement on a charge of conspiracy to defraud the FAA |
| Mar 2022 | Former chief technical pilot Mark Forkner, the only individual charged, is acquitted |
| Nov 2025 | After Boeing was found to have breached the 2021 agreement and a plea deal was rejected, a federal judge dismisses the criminal case under a non-prosecution agreement, while writing that it "fails to secure the necessary accountability" |

---

## 2. Ethical issues, scope, and evidence

### Identifying the issues

The first step of the framework is to list every ethical question the case raises, phrased as a "should," because ethics concerns actions that can seriously affect other people's lives. My initial list covered a wide range of actors:

1. Should companies limit honesty with regulators and customers? *(ASME Canons 6, 7)*
2. Should companies trade safety for other goals? *(Canon 1)*
3. Should engineers purposefully hide the use of MCAS? *(Canon 7)*
4. Should fleet engineers certify pilot training? *(Canon 2)*
5. Should engineers let business considerations shape the design of MCAS? *(Canon 6)*
6. Should organizations discourage whistleblowers? *(Canons 1, 9)*
7. Should Boeing have blamed pilot error after the first fatal crash? *(Canon 7)*
8. Should airlines pressure pilots to keep flying after the crashes? *(Canon 1)*
9. Should airlines adopt MCAS-equipped aircraft primarily for fuel efficiency? *(Canon 8)*
10. Should airlines plan routes to limit exposure to MCAS failures? *(Canon 1)*

### Narrowing the focus

Completeness beats superficiality, so the framework asks you to narrow to a few issues and justify why they matter more than the rest. Several of the questions above turn out to be symptoms of something further upstream. Question 5 (business influence on design) is the root cause behind most of the others: the commercial goal of avoiding simulator training shaped what MCAS was allowed to be, how it was described, and how hard anyone looked at it. Instead of treating it as its own issue, I use it as the lens that runs through the three questions I chose:

**Issue A: Transparency.** *Should Boeing have withheld information about the expanded scope of MCAS?*
Communication and transparency are what let independent parties check how systems integrate. When MCAS was left out of documentation reviewed by FAA training officials and out of pilot manuals, the checks that might have caught the single-sensor vulnerability never had the chance to work. This issue comes first because none of the other safeguards (certification, training, crew response) mean anything if critical information can simply be kept out of view.

**Issue B: Accountability.** *Should Boeing have attributed the first crash to pilot error?*
Failures are valuable only if they are studied honestly. After Lion Air, the period between the first and second crash was the last chance to prevent more deaths. How Boeing framed the cause determined whether MCAS itself would be fixed or whether the burden would stay on crews. Without accountability, there is no incentive to correct anything, and whatever system is in place to prevent future failures becomes useless.

**Issue C: Self-regulation.** *Should Congress and the FAA have allowed manufacturers to effectively regulate themselves?*
This is the systemic question. Issues A and B are about choices Boeing made; Issue C asks why the structure made those choices so easy. It connects to regulatory capture, competitive pressure, and the global reach of FAA certification decisions.

### Key evidence

The facts I relied on fall into three categories, as the framework recommends.

**Material (technical) facts**
- Moving the engines forward and up created the pitch-up tendency that MCAS was meant to mask, so that pilots would not need extra training *(PBS Frontline, 2021)*.
- MCAS authority was increased late in development, giving it far more control of the aircraft, and key FAA certification personnel were not informed *(DOT OIG, AV2020037, 2020)*.
- MCAS took its input from a single AOA sensor, a single point of failure that could trigger the system and take control from the pilots *(DOT OIG, 2020)*.
- The AOA Disagree alert functioned only with an optional indicator that about 20 percent of customers bought, limiting the diagnostic information available to most crews *(DOT OIG, 2020; House Committee, 2020)*.
- Boeing's simulator hazard tests did not include an AOA sensor failure, so the failure mode that caused both crashes was never trained *(NTSB ASR-19-01, 2019)*.

**Individual facts**
- Boeing described MCAS to the FAA as a narrow extension of the existing speed-trim system that would activate only in limited conditions, which reduced the FAA's scrutiny of it *(DOT OIG, 2020)*.
- Mark Forkner, Boeing's chief technical pilot for the MAX, asked that references to MCAS be removed from pilot materials. In 2016 he described MCAS behavior in the simulator as "egregious" and wrote that he had "basically lied to the regulators (unknowingly)" *(House Committee, 2020; PBS Frontline, 2021)*.
- The Lion Air crew on the flight before the crash used the stabilizer trim cutout switches to stop the uncommanded trim, but the event was not fully reported or resolved by maintenance *(DOT OIG, 2020)*.
- The 737 MAX chief project engineer approved MCAS without fully understanding it, according to the House Committee *(House Committee, 2020)*.

**Organizational facts**
- On March 19, 2019, the Secretary of Transportation asked the Inspector General for a full factual history of the MAX certification, which documented errors across Boeing and the FAA *(DOT OIG, 2020)*.
- Training goals drove how Boeing presented MCAS to the FAA. The $1 million-per-aircraft Southwest penalty biased the whole effort toward minimizing MCAS *(PBS Frontline, 2021; House Committee, 2020)*.
- Nearly 40 percent of Boeing's Authorized Representatives reported undue pressure in a 2016 survey *(House Committee, 2020)*.
- FAA guidance allowed Boeing to assume an ideal pilot response, which put an unrealistic burden on crews *(NTSB ASR-19-01, 2019)*.
- The criminal resolutions, a deferred prosecution agreement and later a non-prosecution agreement, settled matters at the corporate level, and the only individual prosecuted was acquitted *(DOJ, 2021; AP, 2022, 2025)*.
- Decades of constrained FAA budgets pushed the agency toward relying on manufacturer engineers to certify their own designs, and the broader history of engineering standards shows how much technical rule-making has been delegated to private, consensus-based bodies since the founding of organizations like ISO after World War II *(Yates & Murphy, 2019)*.

---

## 3. Assumptions and definitions

### Reasonable assumptions

Facts are always missing. The framework asks you to name the gaps and make reasonable, evidence-based assumptions instead of quietly filling them in. Five gaps matter most here.

| Missing fact | Reasonable assumption | Supporting evidence |
|---|---|---|
| Why the AOA input to MCAS had no redundancy | The sensor architecture was set when MCAS was a narrow, high-speed function. When its scope expanded, no one reopened the question of whether one sensor was still adequate. | MCAS was expanded late in development; the single-sensor design stayed the same. |
| How many Boeing employees felt pressure but stayed silent | Some engineers felt enough pressure that they feared retaliation for raising concerns. | Nearly 40 percent of ARs reported undue pressure; a $1 million-per-plane penalty hung over any outcome that required simulator training. |
| Exactly what the earlier Lion Air crew experienced and why they recovered | Not every MCAS activation can be saved, even by skilled pilots. The earlier crew may have had more altitude, time, or help (a third pilot in the cockpit) than the crews that crashed. | Boeing's simulations did not reflect real failure conditions; the Ethiopian crew used the cutout procedure and still could not recover. |
| How much regulatory work Boeing engineers were effectively doing on their own designs | Engineers reviewed their own designs less rigorously than an independent regulator would have. | FAA delegation under ODA; reduced FAA technical capacity; the design failed. |
| Whether executive incentives rewarded schedule and cost over safety | Leadership was rewarded, directly or indirectly, for delivering the MAX quickly and without new training requirements. | Executives pushed hard to get the plane to market; training avoidance had a direct dollar value. |

These assumptions shape the analysis in a specific way. They point responsibility toward *structures* (sensor architecture decisions that were never revisited, incentive systems, delegated oversight), not only toward the individuals who happened to be in the room.

### Clarifying value-laden terms

Ethical judgments depend on words like "safe" and "accountable," and the people involved in this case used them very differently. Below are five terms as Boeing, crash victims' families, and the FAA might reasonably define them, based on their actions and statements, followed by the definition this essay uses.

**"Good"**
- *Boeing:* what produces profit and keeps the program on schedule.
- *Families:* what protects the safety of the people on board.
- *FAA:* what increases reliability and transparency in the system.

If "good" means profitable, minimizing MCAS was a good decision until the first crash. Under either of the other definitions it was not. **Working definition:** a good engineering decision is one that serves the people who bear its risks, with commercial benefit as a legitimate but secondary goal.

**"Safe"**
- *Boeing:* safe under ideal or assumed conditions, including a textbook pilot response.
- *Families:* safe in any reasonably foreseeable operating condition.
- *FAA:* safe to an extremely high, quantified degree of certainty.

This term carries the most weight in the case. Under Boeing's working definition, MCAS was arguably safe, because a pilot who instantly recognized runaway trim and flipped the cutout switches could recover. Under the families' definition it plainly was not: a single sensor failure produced a cockpit full of conflicting alarms that real crews could not sort out in time. The FAA's definition sits in between, but it is only as good as the assumptions fed into the probability analysis. **Working definition:** a system is safe when it stays controllable by realistically trained crews under foreseeable failures, including failures of the system's own inputs.

**"Clear" (transparent)**
- *Boeing:* providing technically accurate information when asked.
- *Families:* clearly communicating dangers to everyone who could be affected, without waiting to be asked.
- *FAA:* proactively bringing system changes to the regulator's attention.

If transparency only means answering the questions regulators think to ask, Boeing can argue it met its obligations, since much of the information about MCAS existed somewhere in its submissions. If transparency means proactive disclosure of safety-critical changes, Boeing clearly fell short. **Working definition:** proactive, understandable disclosure of safety-critical information to every party whose decisions depend on it.

**"Accountability"**
- *Boeing:* apologizing once wrongdoing is legally proven.
- *Families:* reparations, plus concrete steps that prevent future accidents.
- *FAA:* systemic reform that prevents future accidents.

Under Boeing's definition, its conduct after Lion Air looks defensible: nothing had been proven, so nothing needed to be admitted. Under the families' or the FAA's definition, accountability begins with honest investigation, before legal proof, because its purpose is prevention. **Working definition:** accepting responsibility for understanding and correcting a failure, starting at the moment there is credible evidence of one.

**"Effective"**
- *Boeing:* does the job required and no more.
- *Families:* always does the job.
- *FAA:* satisfies all applicable regulations.

MCAS was "effective" by Boeing's standard: it made the MAX handle like an NG in the certification envelope. It was "effective" by the FAA's standard too, since the airplane was found compliant. It failed only by the families' standard, which is the one that matters when a system has authority over the aircraft. This gap between compliance and real-world performance runs through the whole case.

The pattern across all five terms is consistent. Boeing's definitions are narrow and tied to legal or contractual minimums. The families' definitions are broad and tied to outcomes. Which set you adopt largely determines the verdict. If these words mean mere compliance, engineers defer to hierarchy and industry self-regulation continues. If they are defined ethically and publicly, engineers have to uphold safety independently, which calls for broader public accountability and deeper changes in corporate responsibility. This essay uses the broader definitions because the ASME Code itself does: its first canon is about the *public's* safety, not regulatory compliance.

---

## 4. Ethical analysis

### Refining the questions

The framework asks that each issue be stated as specifically as possible, name who actually holds decision-making authority, and reflect structural factors like regulatory capture and competitive pressure. Refined, the three questions become:

- **A.** Before the MAX entered service, should the Boeing engineers and technical pilots responsible for MCAS documentation have disclosed the 2016 expansion of MCAS's authority and operating range to FAA certification engineers, FAA training evaluators, and airlines, even though disclosure risked triggering simulator training requirements and contractual penalties?
- **B.** In the months after Lion Air 610, should Boeing's leadership and engineers have framed the accident around crew response to a "runaway stabilizer," rather than openly identifying MCAS's single-sensor design as a cause?
- **C.** Should Congress and FAA leadership have kept a certification structure in which manufacturer-employed Authorized Representatives make compliance findings on their own company's designs under schedule and cost pressure?

### The relevant canons

The ASME Code of Ethics opens with three fundamental principles. Engineers use their knowledge for the enhancement of human welfare. They are honest and impartial, serving with fidelity their employers *and* the public. And they strive to increase the competence and prestige of the profession. Four of its canons do most of the work in this case:

- **Canon 1:** Engineers shall hold paramount the safety, health, and welfare of the public.
- **Canon 2:** Engineers shall perform services only in areas of their competence.
- **Canon 4:** Engineers shall act as faithful agents or trustees for each employer or client, and avoid conflicts of interest.
- **Canon 7:** Engineers shall issue public statements only in an objective and truthful manner.

Other engineering codes state the honesty obligation even more directly. The NSPE Code, for example, has a separate canon requiring engineers to avoid deceptive acts. In what follows, I treat truthfulness and non-deception together as the honesty obligation.

### Issue A: Withholding the expanded scope of MCAS

**Stakeholders.** *Primary:* pilots, who were expected to diagnose a system they had never been told existed; passengers; and the FAA, whose oversight depended on accurate submissions. *Secondary:* other Boeing engineers who relied on documentation being complete, and the families of crash victims. *Decision-makers:* Boeing's chief project engineer, the technical pilots who interfaced with FAA training evaluators, and the managers who approved what went into submissions and manuals.

**Conflict.** Canon 7 (truthfulness) and Canon 1 (public safety) pointed toward full disclosure. Canon 4, read as loyalty to the company's commercial interest, pointed toward minimizing MCAS so the airplane could keep its common type rating and Boeing could avoid the Southwest penalty. Canon 2 enters as well: the House Committee found that the chief project engineer approved MCAS without fully understanding it, which means at least one person signing off was working beyond what they actually knew.

**Hierarchy.** Canon 1 takes precedence. The ASME Code's interpretive criteria say engineers shall not approve plans or specifications that are not of a design safe to the public. More importantly, Canon 4 does not actually conflict with Canons 1 and 7 when read properly. A *faithful* agent does not help an employer hide a hazard that will eventually kill people and cost the company billions. The $2.5 billion criminal resolution, a 20-month grounding, and lasting damage to Boeing's reputation show that concealment served no one's real interest, including Boeing's. The conflict was between public safety and a short-term schedule and cost target, and that is not a close call.

**Answer.** Yes, they should have disclosed it. Under the working definition of transparency (proactive disclosure to everyone whose decisions depend on the information), the people responsible for MCAS documentation had an obligation to flag the 2016 changes directly to FAA certification engineers and training evaluators, and to make sure pilots knew the system existed. This holds even though the information may have existed somewhere in Boeing's technical files. Information that is technically available but effectively buried does not meet the standard.

### Issue B: Attributing the first crash to pilot error

**Stakeholders.** *Primary:* every pilot then flying the MAX, and every future passenger, because the time between the two crashes was when lives could still be saved. *Secondary:* the public's trust in aviation and the families of Lion Air victims. *Decision-makers:* Boeing leadership and the engineers supporting the accident investigation, alongside the investigating authorities.

**Conflict.** Canon 7 requires objective and truthful public statements. Canon 1 requires that the public's safety come first. Pointing to the existing runaway-stabilizer checklist was technically defensible, since cutting out electric trim *can* stop MCAS. But it shifted the burden to crews and implied the airplane did not need a fix. That protected Boeing's legal and commercial position (Canon 4, read narrowly) at the expense of honesty and safety.

The evidence against the pilot-error framing was strong. MCAS repeatedly re-activated from a single faulty sensor, alongside a cascade of other warnings. The FAA's own internal risk analysis after Lion Air projected roughly 15 more fatal accidents over the fleet's life without a fix. And the Ethiopian crew did reach for the cutout switches, then found the manual trim wheel nearly impossible to turn at high speed.

**Hierarchy.** Truth (Canon 7) and safety (Canon 1) both outrank company loyalty here. In this case the usual ordering was reversed: loyalty was put ahead of truth and safety, which is the opposite of what the code requires. Under the working definition of accountability, responsibility starts when there is credible evidence of a failure, not when a court confirms it.

**Answer.** No. After Lion Air, Boeing should have openly identified MCAS's design as a contributing cause, pushed for immediate interim restrictions or a fix, and made sure every MAX crew understood the failure mode in detail. Framing a known design vulnerability as a crew performance problem delayed the corrective action that might have saved the 157 people aboard Ethiopian 302.

### Issue C: Allowing the industry to regulate itself

**Stakeholders.** *Primary:* FAA staff and Boeing engineers serving as Authorized Representatives, who held the conflicting roles. *Secondary:* pilots and passengers worldwide, since many foreign regulators had historically relied on FAA certification. *Decision-makers:* Congress, which sets FAA funding and authority, and FAA leadership, which designs and oversees delegation.

**Conflict.** Delegation puts Canon 1 and Canon 4 in direct conflict inside a single person. An AR is paid by Boeing, evaluated by Boeing managers, and working on Boeing's schedule, and at the same time is supposed to make impartial findings on the public's behalf. The ASME Code's fundamental principle of being "honest and impartial" is very hard to sustain when your employer is also the party you are judging. The House Committee documented cases where FAA management sided with Boeing over the findings of the agency's own technical experts, which is what regulatory capture looks like in practice.

**Hierarchy.** This question differs from A and B because the conflict is *built into the structure*. Individual engineers can and should still put Canon 1 first. But a system that forces thousands of engineers to resolve the same conflict, every day, under pressure, will produce failures. The point is not that delegated engineers are dishonest. It is that the system never needed to pit safety against employer loyalty in the first place. If regulators were independent, those two canons would rarely collide.

**Answer.** No, not in the form that existed. Some delegation is probably unavoidable, given the technical depth of modern aircraft and the FAA's limited staff. But Congress and the FAA should not have allowed a structure in which manufacturer employees made safety-critical findings without independent technical review, effective protection from management pressure, and an FAA with enough expertise to know which questions to ask.

### Is the hierarchy universal?

The framework asks whether the precedence chosen applies always or only to this case. I conclude that **Canon 1's precedence is universal in life-critical engineering**: public safety always outranks employer interest when people's lives depend on the system. What is case-specific is *how sharply* the canons conflicted. In the MAX case, commercial incentives (the training penalty, the race with Airbus) and structural conditions (delegated oversight, derivative certification) made the conflict unusually sharp. Engineers in better-designed systems face these tradeoffs less often and less intensely. That observation leads directly to the last two steps of the framework.

---

## 5. Constraints and solutions

### Practical constraints

The answers above describe what *ideally* should have happened. Real engineers work under constraints that limit what any one person can do, and an honest analysis has to account for them. These constraints don't erase responsibility, but they help explain why reasonable people failed to act, and they show where prevention efforts should focus.

**Organizational pressure and job security.** Engineers worked in a culture where schedule and cost were urgent and dissent was costly. Formally objecting to how MCAS was characterized, or refusing to sign off on documentation, could have been a career-ending decision. The survey data on undue pressure suggests this fear was common, not hypothetical.

**Regulatory ambiguity and diffused responsibility.** Delegation blurred who was responsible for what. An engineer could reasonably believe that meeting the FAA's minimum requirements, as interpreted by Boeing's own ARs, was enough, even if it fell short ethically. When everyone assumes someone else is the final check, no one is.

**Information silos and limited influence.** MCAS cut across flight controls, aerodynamics, the safety assessment, and pilot training. Engineers working on one subsystem often lacked visibility into the others. The technical pilot who described MCAS to the FAA, for example, has maintained he was not told about the 2016 changes. Individuals with partial information may have doubted that their concerns were valid, or believed they would be dismissed.

**Hierarchical culture.** A culture that rewards conformity discourages engineers from challenging management decisions or established practice. The House Committee's account of how Boeing's culture shifted from an engineering focus toward a financial one after the McDonnell Douglas merger describes exactly this kind of environment.

**Economic and competitive pressure.** The A320neo threat, the commitment to avoid simulator training, and production-rate targets all pushed toward speed. Each of these pressures was legitimate business reasoning taken alone. Together they narrowed what engineers felt free to question.

**Assumed global oversight.** Because the FAA's certification carried weight worldwide, engineers may have assumed that if a serious problem existed, someone else (another regulator, another review) would catch it. That diluted each person's sense of individual responsibility.

### Prevention at three levels

The final step of the framework asks which strategies could have *prevented* these problems, at the individual, organizational, and systemic levels. Each should target one of the constraints above.

**Individual level**
- *Ethics training aimed at the actual conflict.* Engineers need training specifically on conflicts between employer loyalty and public safety, including practice in escalating concerns through formal channels and knowing when an obligation to the public overrides an instruction. This targets the job-security and conformity constraints by making ethical dissent a practiced skill instead of a one-time gamble.
- *Documentation habits.* Writing down safety concerns, assumptions, and the reasoning behind design changes creates a record that is harder to ignore and protects the engineer who raised the issue. Had the rationale for leaving the single-sensor architecture unchanged after the 2016 expansion been recorded, it would have invited the question nobody asked.
- *Professional networks.* Connections outside the immediate chain of command, such as professional societies, mentors, and peers at other firms, counter professional isolation and give engineers a reality check when internal pressure distorts what seems normal.
- *Competence boundaries.* Engineers who approve a system should be able to explain how it fails. Canon 2 is not satisfied by signing off on something you don't fully understand.

**Organizational level**
- *Independent safety review with real authority.* A safety review board that reports outside the program's management chain and can halt certification would directly address hierarchical pressure. Its job is to ask "what happens when this input is wrong?" for every system with control authority.
- *Information transparency across teams.* Any change to a safety-critical system's authority or operating envelope should trigger mandatory re-review of the assumptions built on it, including sensor architecture, hazard classification, and training. This targets information silos, the gap that let MCAS grow while its single-sensor design stayed fixed.
- *Strong whistleblower protections.* Confidential reporting channels with genuine protection from retaliation, and visible follow-through on reports, would lower the cost of dissent.
- *Cultural and incentive changes.* As long as executive and program incentives reward schedule and cost while safety is treated as a constraint to be satisfied, the same pressures will return. Safety performance has to show up in how leaders are evaluated and paid.

**Systemic level**
- *Regulatory independence.* Delegation should be restructured so that findings on safety-critical systems require independent FAA technical review, and the FAA needs funding and staff to keep that expertise in-house. The Aircraft Certification, Safety, and Accountability Act of 2020 moved in this direction by tightening oversight of delegated work, adding whistleblower protections, and requiring disclosure of safety-critical information. Whether it is enough depends on enforcement and funding.
- *International coordination.* After the grounding, regulators in Europe, Canada, and elsewhere insisted on their own reviews before allowing the MAX to return. Formalizing that independent scrutiny means a single country's certification decision is no longer a single point of failure for the world's fleet.
- *Realistic human-factors standards.* Certification guidance should require that assumptions about pilot response be validated against realistic, multi-alert failure scenarios, as the NTSB recommended, instead of assuming a textbook reaction.
- *Taking safety out of competition.* Industry-wide agreements and regulations that hold all manufacturers to the same disclosure and training standards would keep safety from becoming a competitive disadvantage. A promise like a $1 million-per-aircraft "no simulator" guarantee should not be possible for a system with authority over flight controls.
- *Meaningful accountability.* Corporate settlements that do not reach the decisions behind the conduct weaken deterrence. When a federal judge approving the final resolution in 2025 wrote that it failed to secure the accountability needed to protect the flying public, it showed this gap is still open.

---

## 6. Conclusion

All three "should" questions get the same answer, and for connected reasons. Boeing should not have withheld the expanded scope of MCAS, because truthfulness and public safety outrank a training-cost target, and because a faithful agent does not help an employer bury a hazard. Boeing should not have framed Lion Air as a pilot-error event, because accountability starts with credible evidence, not with legal proof, and the months between the crashes were when lives could still be saved. And Congress and the FAA should not have allowed a certification structure that made engineers referee their own employer's work under pressure, because that structure manufactured exactly the conflict the ASME Code warns against.

The broader lesson for engineers is about definitions. Nearly everyone involved could say, by some definition, that MCAS was safe, the documentation was clear, the system was effective, and the certification was compliant. The case shows how wide the gap between those narrow definitions and the public's understanding of the same words can grow, and what it costs when it does. Canon 1 says engineers hold the public's safety paramount. That means the public's definition of safety, not the one that fits the schedule.

The MAX case also shows that individual virtue is necessary but not sufficient. The constraints these engineers faced (pressure, silos, diffused responsibility, an assumption that someone else would catch the problem) are the normal conditions of work in large organizations. Ethical engineering has to be designed into the structure the same way redundancy is designed into a flight-control system. A safety-critical system should not depend on one sensor, and an ethical system should not depend on one engineer being brave.

---

### References

- Associated Press. "Former Boeing test pilot found not guilty of deceiving FAA." March 23, 2022.
- Associated Press / NPR. "Boeing won't face criminal charge over 737 Max crashes that killed hundreds of people." November 7, 2025.
- American Society of Mechanical Engineers. *Code of Ethics of Engineers* (Society Policy P-15.7) and *Criteria for Interpretation of the Canons*.
- Federal Aviation Administration. "Boeing to Pay $6.6 Million in Penalties to FAA." February 25, 2021.
- Luegenbiehl, H. C., & Clancy, R. F. *Global Engineering Ethics.* Butterworth-Heinemann, 2017; and course handout, "Luegenbiehl Framework Steps 9 and 10."
- National Transportation Safety Board. *Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance.* Safety Recommendation Report ASR-19-01, September 19, 2019.
- PBS Frontline / The New York Times. *Boeing's Fatal Flaw.* 2021.
- U.S. Department of Justice. "Boeing Charged with 737 Max Fraud Conspiracy and Agrees to Pay over $2.5 Billion." January 7, 2021.
- U.S. Department of Transportation, Office of Inspector General. *Timeline of Activities Leading to the Certification of the Boeing 737 MAX 8 Aircraft and Actions Taken After the October 2018 Lion Air Accident.* Report AV2020037, June 29, 2020.
- U.S. Department of Transportation, Office of Inspector General. *Weaknesses in FAA's Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8.* February 23, 2021.
- U.S. House Committee on Transportation and Infrastructure. *The Design, Development & Certification of the Boeing 737 MAX.* Final Committee Report, September 2020.
- Yates, J., & Murphy, C. N. *Engineering Rules: Global Standard Setting since 1880.* Johns Hopkins University Press, 2019.
