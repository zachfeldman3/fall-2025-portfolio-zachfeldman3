---
layout: default
title: "Engineers and Society Essay"
description: Engineers and Society Essay
category: class
---

# What Boeing Needed to Prove Before Certifying the 737 MAX
### Zach Feldman | Mechanical Engineering | Cornell University

The detail that stuck with me when we first talked about Lion Air Flight 610 was how many times the pilots tried to correct the airplane. Over roughly six minutes, the airplane automatically trimmed nose down more than 20 times. The pilots kept trying to correct this by applying nose-up trim but toward the end, their corrections no longer fully offset what the airplane was doing. [1, p. 2]

If I were reviewing that design and someone asked me whether the pilots could override the system, I could use that flight to argue that they could. I could give a technically accurate answer and leave out the part that mattered most to everyone on board. What happened five seconds after the pilots let go of the switch that overrided the MCAS system?

## What the Pilots Were Dealing With

Boeing developed the Maneuvering Characteristics Augmentation System (MCAS) to reduce the 737 MAX’s tendency to pitch up under certain conditions. The airplane had two sensors measuring angle of attack and the original MCAS only relied on one of those sensors a time. In manual flight with the flaps up, a high enough reading could cause MCAS to move the horizontal stabilizer, the surface on the tail that helps control pitch. If the reading stayed high after the pilot corrected the trim, MCAS could command nose-down trim again five seconds later. [1, pp. 3–4]

On Lion Air 610, the left sensor read about 20 degrees higher than the right. The captain’s control column was shaking to warn of a possible stall, and the two sides of the cockpit showed different airspeeds and altitudes. The first officer even asked air traffic control to confirm the airplane’s altitude and speed. All 189 people on board died on October 29, 2018. On March 10, 2019, Ethiopian Airlines Flight 302 crashed after a similar sequence of conflicting indications and automatic trim commands. All 157 people on board died as well. [1, pp. 2–3]

I think Boeing’s engineering leadership should have held up approval until the team investigated repeated activation and demonstrated how the airplane would behave with conflicting sensor readings after the initial incident. The Federal Aviation Administration (FAA) should have independently checked that demonstration as well. I’d reach that conclusion even if both crews had landed safely and no one died.

## What Would Have Counted as a Successful Test?

The flight immediately before Lion Air 610 is the one I’d bring up if I were arguing the other side. A different crew flew the same airplane, experienced similar warnings, used the stabilizer trim cutout switches and landed safely. That’s probably the strongest argument for relying on pilot intervention. A crew actually did what the safety assessment depended on. The question is how consistently could other crews do it. [1, pp. 2–3]

In its simulator assessment, Boeing introduced stabilizer movement at a rate and duration consistent with MCAS. The pilots felt the change in control forces and could see the trim wheel move. Boeing didn’t introduce the faulty angle-of-attack reading that could cause that movement along with the other warnings. The National Transportation Safety Board (NTSB) found that the assessment missed the combined effect of those indications on the crew’s response. [1, pp. 5–8]

## Who Gets to Define Safety?

Using Luegenbiehl’s framework, I went back to the lecture where we talked about whether Boeing should be allowed to regulate itself, whether aircraft standards should be international and whether employees should be able to speak up without punishment. I chose these over concerns about shareholders, criminal liability, etc because the people deciding what to test could still change the design and prevent future accidents from occuring. The first thing I had to settle was what I meant by safe.

An engineer might call a design safe once it meets the agreed requirements. An FAA reviewer might ask whether the evidence verifies those requirements. If I were explaining the test to a passenger’s family, I’d expect them to be direct and ask "Did you give the test pilots all the warnings our pilots had to sort through during the incident?" Under the first definition, a successful correction could close the issue. Under the definition I’d use, the team still owes the family an answer. Just because a set of requirements are agreed upon does not necessarily ensure that they are safe.

## Should Engineering Leadership Have Investigated Further?

100%, even if senior management didn’t know the full extent of the risk. I’d assign responsibility based on what each person could see and what they were able to change. An engineer who sees a repeat command can flag it. The engineering lead can get the controls, flight test and human factors teams in the same room and keep the issue open until somebody tests the entire sequence.

I don’t know which executives saw which warnings. I’d compare dated design reviews with the correspondence sent to management. A clear warning followed by a decision to skip a test would change my judgment of that manager. If the warning never left the team, I’d look at who decided it was resolved. I’d also compare test requests against schedule decisions before claiming that pressure to compete with Airbus caused anyone to drop a particular test. The competitive pressure to get the Boeing MAX out was intense and each specific person's motive is a separate question. [3, pp. 2957–2960]

Now, I wouldn’t infer negligence from a crash alone. The American Society of Mechanical Engineers (ASME) addresses negligence in its code of ethics. Canon 3 gives supervisors a role in developing engineers’ professional judgment. One way to ensure proper judgement is to let a junior engineer see how a concern they raised was resolved. If all they hear is that the release date stayed the same, what are they likely to do the next time? [4]

## Should Boeing Have Required Both Sensor Inputs?

I think the answer to this is very real. Two sensors can tell you they disagree without telling you which one is right. That’s already useful. I’d want the team to explain why the airplane should keep commanding nose-down trim when it has evidence that the measurement driving that command may be wrong.

Disabling MCAS on disagreement also creates a design problem. The pilots could lose the handling assistance when they actually need it. I’d require tests of both cases, with a false high reading and with a genuinely high angle of attack and one bad sensor. I’d also limit how much the system could move the stabilizer so a persistent error couldn’t keep undoing the pilot’s corrections. I’d look for the original trade study and hazard analysis to see whether the team compared those risks or assumed the pilot would recover. Boeing’s later design used both inputs and limited repeated activation, showing that an alternative was feasible. [5, safety items 1–2]

ASME Canon 2 matters here. I’d want a flight controls engineer to explain the logic and a human factors specialist to evaluate what a crew could reasonably recognize. Neither can answer the whole question alone. [4]

## Should the FAA Have Checked the Design Independently?

Yes.  The FAA actually delegated specific certification work to Boeing while retaining authority over the approval. The distinction matters because the FAA could have kept Boeing’s technical expertise and still challenged the assumptions that carried the most risk. [2, p. 15]

Let's consider what changed during development. Boeing expanded MCAS to lower speeds and increased its maximum stabilizer movement from 0.55 to 2.5 degrees. The internal revision documents weren’t required submissions. The FAA representative who agreed to remove MCAS references from the flight crew manual told investigators he understood the earlier limits still applied. That’s a very specific breakdown in trust. I’d require the design team to reopen the training decision whenever the behavior it was based on changed. [2, pp. 20–21]

A manufacturer might judge trust by whether airlines keep buying its airplanes. A passenger has to trust that somebody asked the difficult questions before selling the first one. I think the FAA, as a government and taxpayer funded agency, owes passengers a record of that work.

I’d check the FAA’s test records against the final software revision. Evidence that an independent team challenged the crew response assumptions on that version would weaken my concern about reliance on Boeing. A signature on the earlier version wouldn’t. Accountability means someone can explain which version they approved, what they tested and why they accepted the remaining risk.

## What I Would Change Before Signoff

An individual engineer may have access to only one part of the design and a manager who controls their next assignment. I’d document the failure sequence and the missing test, then use a protected reporting channel if the concern went unresolved. Boeing should give an independent safety lead authority to pause approval, protect reports from retaliation, and send the technical resolution back to the person who raised it to see if their concern is satisfied.

I’d also protect the engineer even if the test proved them wrong. Otherwise, we’re asking the person with the least access to the full design to prove there’s a problem before they can safely ask the people who could find out.

Regulators have limited staff. I’d reserve direct FAA review for changes like an increase in control authority or a new reliance on pilot intervention. I’d also push for a common international requirement to test combined warnings, with each regulator free to demand more evidence. Crews flying the same airplane deserve the same baseline wherever they fly.

## What I Would Be Willing to Sign

ASME’s first two principles tie engineering to human welfare and honest service. Canon 4 makes loyalty to an employer a duty, and Canon 7 requires truthful public statements. A public claim that pilots could override MCAS would need to explain when it could activate again. Leaving that part out would tell passengers very little about their actual risk.

Canon 1 puts public safety first. That priority always holds. Cost and schedule always come second and they can’t make up for a missing test. [4]

I’d ask an independent test team to introduce a bad sensor reading without telling the crew which failure to expect. I’d want to see how long it took different crews to identify the problem, how far the airplane deviated while they worked through it and what happened after each correction. If the design only worked when the crew knew ahead of time which warning to focus on, I wouldn’t sign off. I’d want the design changed and the test run again.

The question I’ll take into my own design reviews is the one I’d ask about that trim switch. Once the person using my design has done exactly what I expected them to do, what does my design do next?

## Sources

[1] National Transportation Safety Board (2019). Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance. ASR-19-01, September 19.

[2] U.S. Department of Transportation, Office of Inspector General (2020). Timeline of Activities Leading to the Certification of the Boeing 737 MAX 8 Aircraft and Actions Taken After the October 2018 Lion Air Accident. AV2020037, June 29.

[3] Herkert, J., Borenstein, J., & Miller, K. (2020). The Boeing 737 MAX: Lessons for Engineering Ethics. Science and Engineering Ethics, 26, 2957–2974.

[4] American Society of Mechanical Engineers (2021). Code of Ethics of Engineers. Policy P-15.7, Fundamental Principles I–II and Canons 1–4 and 7.

[5] Federal Aviation Administration (2020). Summary of the FAA’s Review of the Boeing 737 MAX. November 18, safety items 1 and 2.

Framework adapted from Cornell MAE 4300, Weeks 7–9 activity worksheets and Sample Responses for Luegenbiehl Framework Steps 9 and 10 (Fall 2026).
