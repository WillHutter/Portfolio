---
layout: project
title: Boeing 737 Max Ethical Analysis
description: An ethical analysis of the Boeing 737 Max and its MCAS flight control system using the Luegenbiehl framework and the ASME Code of Ethics
technologies: Engineering Ethics, Luegenbiehl Framework, ASME Code of Ethics, Technical Writing
---

*Will Hutter · Engineering Ethics, Cornell University · Fall 2026*

## Background

In October 2018, Lion Air Flight 610 crashed into the Java Sea a few minutes after takeoff, killing all 189 people on board. Five months later, in March 2019, Ethiopian Airlines Flight 302 crashed six minutes after takeoff, killing all 157 people on board. Both planes were brand new Boeing 737 Max 8s, and both crashes were caused by the same system: the Maneuvering Characteristics Augmentation System, or MCAS.

The 737 Max was Boeing's answer to the Airbus A320neo, which was taking orders from Boeing's biggest customers. Instead of designing a new plane, Boeing put larger, more fuel efficient engines on the 737, a design that goes back to the 1960s. The 737 sits low to the ground, so the new engines had to be mounted further forward and higher on the wing. This changed how the plane handled. At high angles of attack, the engines made the nose want to pitch up.

MCAS was the fix. When it sensed a high angle of attack, it automatically trimmed the horizontal stabilizer to push the nose down so the Max would feel like the older 737NG. This was important to Boeing's business case. If the Max flew like the NG, pilots could switch over with a short computer course instead of simulator training. Boeing had promised Southwest, its largest Max customer, $1 million per plane if simulator training ended up being required.

The problem was how MCAS was designed and how it was communicated:

- **It relied on one sensor.** MCAS used a single angle of attack (AOA) sensor. If that sensor failed, MCAS could activate when it shouldn't, and it could keep activating over and over.
- **It got more powerful late in development.** In 2016, Boeing expanded MCAS to work at low speeds and increased how far it could move the stabilizer from 0.6° to 2.5° per activation. Key FAA certification engineers and the people who set pilot training requirements were not aware of this change.
- **Pilots weren't told about it.** References to MCAS were removed from pilot training materials.
- **The warning light didn't work on most planes.** The AOA Disagree alert only worked if an airline bought an optional indicator, which only about 20% of customers did. Boeing found this out in 2017 and planned to fix it later.
- **Safety assumptions were unrealistic.** Boeing's safety assessment assumed pilots would recognize and respond to an MCAS failure within seconds. In reality, a sensor failure set off multiple alarms at once, and the crews couldn't sort it out in time.

The certification process also played a role. Under the FAA's delegation program, Boeing employees called Authorized Representatives made many compliance decisions on the FAA's behalf. In a 2016 Boeing survey, nearly 40% of them said they felt undue pressure. Boeing's compliance record wasn't clean either. In 2015 it paid a $12 million FAA penalty over production quality and compliance problems, and in 2021 the FAA fined it another $5.4 million for missing the improvement targets from that agreement.

**Timeline**

- **2012:** Boeing applies to certify the 737 Max
- **2016:** MCAS is expanded and references to it are removed from pilot materials
- **2017:** The FAA certifies the 737 Max and it enters service
- **October 2018:** Lion Air 610 crashes, killing 189
- **November 2018:** Boeing and the FAA point pilots to the existing runaway stabilizer procedure. An internal FAA analysis predicts about 15 more fatal crashes over the life of the fleet if MCAS isn't fixed
- **March 2019:** Ethiopian 302 crashes, killing 157. The Max is grounded worldwide
- **November 2020:** The Max returns to service after about 20 months
- **January 2021:** Boeing agrees to pay $2.5 billion to settle a charge of defrauding the FAA
- **March 2022:** Mark Forkner, the only individual charged, is found not guilty
- **November 2025:** The criminal case against Boeing is dismissed. The judge writes that the deal "fails to secure the necessary accountability"

## Ethical Issues and Evidence

This analysis follows the Luegenbiehl framework, which starts by listing ethical issues as "should" questions. Ten were identified:

1. Should companies limit honesty with regulators and customers?
2. Should companies trade safety for other goals?
3. Should engineers purposefully hide the use of MCAS?
4. Should fleet engineers certify pilot training?
5. Should engineers let business goals shape the design of MCAS?
6. Should companies discourage whistleblowers?
7. Should Boeing have blamed pilot error after the first crash?
8. Should airlines pressure pilots to fly after the crashes?
9. Should airlines buy the Max mainly for fuel efficiency?
10. Should airlines plan routes to avoid MCAS problems?

Most of these come back to question 5. The goal of avoiding simulator training shaped what MCAS was, how it was described, and how closely anyone looked at it. Rather than treat it as its own issue, it is the root cause behind the three issues this analysis focuses on:

**Issue 1: Transparency.** *Should Boeing have withheld information about the expanded scope of MCAS?*
Communication and transparency are what make sure systems integrate well. Hiding MCAS from documentation for regulators prevented checks on how it would integrate with the rest of the plane. None of the other safeguards matter if anything can just be hidden.

**Issue 2: Accountability.** *Should Boeing have blamed pilot error after the first crash?*
Failures need to be studied honestly so they don't happen again. The time between the two crashes was the last chance to save lives. Without accountability, any system in place to prevent future failures is useless because there is no incentive to fix anything.

**Issue 3: Self-regulation.** *Should Congress and the FAA have allowed companies to regulate themselves?*
Issues 1 and 2 are about choices Boeing made. Issue 3 is about why the system made those choices so easy.

**Key evidence**

*Technical*
- Moving the engines forward required MCAS so pilots wouldn't need extra training (PBS Frontline, 2021)
- MCAS authority was increased late in development, but key FAA staff weren't informed (DOT OIG, 2020)
- MCAS had a single point of failure sensor that could trigger the system and take control from pilots (DOT OIG, 2020)
- The AOA Disagree alert was optional and only about 20% of customers bought it (DOT OIG, 2020)
- Boeing's simulator hazard tests didn't include an AOA sensor failure, so pilots were never trained for it (NTSB, 2019)

*Individuals*
- Boeing told the FAA that MCAS was only active in limited situations, which limited the FAA's review (DOT OIG, 2020)
- Mark Forkner, Boeing's chief technical pilot, asked for MCAS to be removed from pilot manuals. In 2016 he wrote that he had "basically lied to the regulators (unknowingly)" (House Committee, 2020)
- On the flight before the crash, a Lion Air crew used the trim cutout switches to stop MCAS, but it wasn't fully reported or fixed by maintenance (DOT OIG, 2020)
- The 737 Max chief project engineer approved MCAS without fully understanding it (House Committee, 2020)

*Organizations*
- Avoiding simulator training, and the $1 million per plane penalty, drove how Boeing presented MCAS to the FAA (PBS Frontline, 2021)
- Nearly 40% of Boeing's Authorized Representatives reported undue pressure (House Committee, 2020)
- FAA guidance let Boeing assume an ideal pilot response, which put an unrealistic burden on pilots (NTSB, 2019)
- The legal settlements were made at the company level, and the only person charged was acquitted (DOJ, 2021; AP, 2022)
- Limited FAA funding pushed the agency to rely on Boeing engineers to certify their own designs (Yates & Murphy, 2019)

## Assumptions and Definitions

### Assumptions

Some facts are missing, so reasonable assumptions have to be made based on the evidence.

- **Missing fact:** Why the AOA sensor had no redundancy.
  **Assumption:** Engineers didn't expect MCAS to be used as widely when they designed the sensor setup, and no one went back to check after it was expanded.
  **Evidence:** MCAS was expanded at the last minute, and the single sensor design never changed.

- **Missing fact:** How many Boeing staff felt pressure and didn't report concerns.
  **Assumption:** Some engineers felt so much pressure that they were afraid of what would happen if they spoke up.
  **Evidence:** Nearly 40% reported feeling pressure, and there was a $1 million per plane penalty if retraining was required.

- **Missing fact:** Exactly what the earlier Lion Air crew experienced when they recovered the plane.
  **Assumption:** Not every MCAS failure can be saved, even with good pilots.
  **Evidence:** Boeing's simulations weren't realistic. The earlier crew may have had more time to react, and the Ethiopian crew followed the procedure and still couldn't recover.

- **Missing fact:** How much Boeing engineers were regulating their own designs.
  **Assumption:** Engineers reviewed their own designs less closely than an independent regulator would have.
  **Evidence:** The FAA let Boeing engineers certify their own work, and the design failed.

- **Missing fact:** Whether executives were rewarded for pushing the plane through.
  **Assumption:** Executives were rewarded for getting the plane out quickly without new training requirements.
  **Evidence:** Executives pushed hard to get the plane to market, and avoiding retraining was worth $1 million per plane.

### Definitions

The same words meant different things to different people in this case. How each word is defined changes the ethical judgment.

**Good**
- Boeing: produces profit
- Families: protects the safety of customers
- FAA: increases reliability and transparency

If "good" means profitable, hiding MCAS was a good decision until the first crash. Under the other two definitions, it never was.

**Safe**
- Boeing: safe under ideal conditions
- Families: safe in any possible operating condition
- FAA: safe with an extremely high degree of certainty

By Boeing's definition, MCAS was safe because a perfect pilot could recover. By the families' definition, it clearly wasn't. One sensor failure caused so many alarms that real pilots couldn't respond in time.

**Clear**
- Boeing: providing information when asked
- Families: clearly communicating the dangers
- FAA: being proactive about communication

If being clear only means answering questions, Boeing could argue it did its job since the information existed somewhere. If it means being proactive, Boeing failed.

**Accountability**
- Boeing: saying sorry once proven wrong legally
- Families: reparations and steps to prevent future accidents
- FAA: steps and systemic reform to prevent future accidents

By Boeing's definition, it didn't need to admit anything after Lion Air because nothing had been proven. By the other definitions, accountability starts as soon as there is evidence of a problem.

**Effective**
- Boeing: does the job required and no more
- Families: always does the job
- FAA: fulfills all regulations

MCAS was effective to Boeing because it made the Max fly like the NG. It was effective to the FAA because the plane passed certification. It was only ineffective by the families' definition, and that is the one that matters when a system can take control of the plane.

Boeing's definitions are all based on the bare minimum. The families' definitions are based on real outcomes. If these words just mean compliance, engineers will keep deferring to management and companies will keep regulating themselves. This analysis uses the broader definitions because the ASME Code does too. Canon 1 is about the public's safety, not just passing regulations.

## Ethical Analysis

The ASME Code of Ethics says engineers should use their skills to improve human welfare and should be honest and impartial, serving both their employers and the public. The canons most relevant to this case are:

- **Canon 1:** Hold paramount the safety, health, and welfare of the public
- **Canon 2:** Perform services only in areas of competence
- **Canon 4:** Act as faithful agents for employers and avoid conflicts of interest
- **Canon 7:** Issue public statements only in an objective and truthful manner

### Issue 1: Should Boeing have withheld information about extending the scope of MCAS?

**Stakeholders**
- Primary: pilots, passengers, FAA
- Secondary: other engineers, families of crash victims
- Decision makers: Boeing's chief engineers and technical pilots

**Conflict:** Canon 7 (truthfulness) and Canon 1 (safety) clashed with Canon 4 (company interests). Being honest about MCAS could have led to simulator training and the Southwest penalty. Canon 2 also applies, since the chief project engineer approved MCAS without fully understanding it.

**Hierarchy:** Canon 1 comes above everything else. Also, Canon 4 doesn't actually support hiding MCAS. A faithful agent doesn't help their employer hide a hazard that will end up killing people and costing the company billions. The $2.5 billion settlement and 20 month grounding show that hiding MCAS didn't even help Boeing.

**Answer:** No. Boeing should have told the FAA certification engineers, training evaluators, and airlines about the expanded MCAS, and made sure pilots knew it existed. Having the information buried somewhere isn't the same as being transparent.

### Issue 2: Should Boeing have swept the cause of the first crash under the rug by blaming pilot error?

**Stakeholders**
- Primary: pilots, future passengers
- Secondary: the public, family members
- Decision makers: Boeing leadership and crash investigators

**Conflict:** Canon 7 requires truthful public statements and Canon 1 puts safety first. Pointing pilots to the runaway stabilizer procedure was technically true, since cutting off trim power can stop MCAS. But it put the blame on pilots and made it seem like the plane didn't need to be fixed. That protected Boeing (Canon 4) at the expense of truth and safety.

The evidence against blaming the pilots was strong. MCAS kept activating from one bad sensor while multiple other alarms went off. The FAA's own analysis predicted around 15 more fatal crashes if MCAS wasn't fixed. The Ethiopian crew did use the cutoff switches, but then couldn't turn the manual trim wheel at high speed.

**Hierarchy:** Truth (Canon 7) and safety (Canon 1) were harmed by prioritizing company loyalty (Canon 4) when the hierarchy should have been the other way around.

**Answer:** No. After Lion Air, Boeing should have identified MCAS as a cause, pushed for a fix right away, and made sure every Max pilot understood the failure. Blaming the pilots delayed the fix that could have saved the 157 people on Ethiopian 302.

### Issue 3: Should Congress have allowed companies to regulate themselves?

**Stakeholders**
- Primary: FAA, engineers
- Secondary: pilots, passengers
- Decision makers: Congress

**Conflict:** Self-regulation puts Canon 1 (safety) directly against Canon 4 (company) for the same person. An Authorized Representative is paid by Boeing, reviewed by Boeing managers, and working on Boeing's schedule, but is also supposed to make fair decisions for the public. It's hard to be impartial when your employer is the one you're judging.

**Hierarchy:** This decision pits Canon 1 against Canon 4 directly, when they wouldn't need to be if regulators were separate. Engineers should still put safety first, but a system that makes thousands of engineers face this conflict every day under pressure is going to fail eventually.

**Answer:** No, not the way it was set up. Some delegation is probably necessary since the FAA can't review everything on modern aircraft. But engineers shouldn't make safety-critical decisions on their own company's designs without independent review, protection from pressure, and an FAA with enough expertise to know what to look for.

### Does the hierarchy always apply?

Canon 1 always comes first for life-critical systems. Public safety always outranks company loyalty when lives are at stake. What was specific to this case was how strong the conflict was. The training penalty, the race against Airbus, and self-regulation made the conflict much worse than it would be with a better system.

## Constraints and Solutions

### Constraints

The answers above are the ideal, but real engineers deal with constraints that make it hard to act. These don't remove responsibility, but they help explain why people didn't act and where prevention should focus.

- **Pressure and job security:** Schedule and cost were top priority, and refusing to sign off on something could have ended a career. The survey shows this fear was common.
- **Unclear responsibility:** Delegation made it unclear who was responsible for what. Engineers could assume that meeting minimum requirements was enough, even if it wasn't ethically. When everyone assumes someone else is the final check, no one is.
- **Information silos:** MCAS involved flight controls, aerodynamics, safety, and training. Engineers working on one part didn't see the others. Forkner has said he wasn't told about the 2016 changes.
- **Company culture:** Boeing's culture discouraged challenging management. The House Committee described a shift from an engineering focus to a financial focus after the McDonnell Douglas merger.
- **Competition:** The A320neo, the promise to avoid simulator training, and production targets all pushed for speed.
- **Assumed oversight:** Since FAA certification is trusted around the world, engineers may have assumed someone else would catch a serious problem.

### Solutions

**Individual**
- Ethics training focused on conflicts between company loyalty and public safety, including how to escalate concerns
- Documenting safety concerns and the reasoning behind design changes, so problems are harder to ignore and the engineer who raised them is protected
- Building professional networks outside the company for support and a reality check
- Only approving systems you fully understand, as Canon 2 requires

**Organizational**
- A safety review board outside the program's management that can stop certification
- Required re-reviews whenever a safety-critical system changes, including sensors, hazard ratings, and training. This would have caught MCAS growing while the single sensor stayed the same
- Real whistleblower protections and follow-through on reports
- Making safety part of how leaders are evaluated and paid, not just schedule and cost

**Systemic**
- Independent FAA review of safety-critical systems, with enough funding and staff to keep that expertise. The Aircraft Certification, Safety, and Accountability Act of 2020 was a step in this direction
- International regulators doing their own reviews instead of relying on one country's decision, like they did before the Max returned to service
- Requiring that pilot response assumptions be tested in realistic scenarios with multiple alarms, as the NTSB recommended
- Industry-wide standards for disclosure and training so safety isn't a competitive disadvantage. A deal like the $1 million "no simulator" promise shouldn't be possible for a flight control system
- Real accountability for the people behind decisions, not just company-level settlements

## Conclusion

All three questions have the same answer. Boeing should not have hidden the expanded MCAS, because truth and safety come before avoiding training costs. Boeing should not have blamed pilot error after Lion Air, because accountability starts when there is evidence, not when there is legal proof, and that was the time when lives could still be saved. Congress and the FAA should not have let manufacturers regulate themselves, because that system created the exact conflict the ASME Code warns against.

The biggest takeaway is how much definitions matter. Almost everyone involved could say, by some definition, that MCAS was safe, clear, effective, and compliant. The gap between those definitions and what the public expects is what cost 346 lives. Canon 1 means engineers hold the public's definition of safety paramount, not the one that fits the schedule.

This case also shows that good individuals aren't enough. Pressure, silos, and unclear responsibility are normal in large companies. Ethics has to be built into the system the same way redundancy is built into a flight control system. A safety-critical system shouldn't depend on one sensor, and an ethical system shouldn't depend on one engineer speaking up.

## References

- Associated Press. "Former Boeing test pilot found not guilty of deceiving FAA." March 23, 2022.
- Associated Press / NPR. "Boeing won't face criminal charge over 737 Max crashes that killed hundreds of people." November 7, 2025.
- ASME. *Code of Ethics of Engineers* (Society Policy P-15.7).
- FAA. "Boeing to Pay $6.6 Million in Penalties to FAA." February 25, 2021.
- Luegenbiehl, H. C., & Clancy, R. F. *Global Engineering Ethics.* Butterworth-Heinemann, 2017.
- NTSB. *Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance.* ASR-19-01, September 19, 2019.
- PBS Frontline. *Boeing's Fatal Flaw.* 2021.
- U.S. Department of Justice. "Boeing Charged with 737 Max Fraud Conspiracy and Agrees to Pay over $2.5 Billion." January 7, 2021.
- U.S. DOT Office of Inspector General. *Timeline of Activities Leading to the Certification of the Boeing 737 MAX 8 Aircraft.* AV2020037, June 29, 2020.
- U.S. DOT Office of Inspector General. *Weaknesses in FAA's Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8.* February 23, 2021.
- U.S. House Committee on Transportation and Infrastructure. *The Design, Development & Certification of the Boeing 737 MAX.* September 2020.
- Yates, J., & Murphy, C. N. *Engineering Rules: Global Standard Setting since 1880.* Johns Hopkins University Press, 2019.
