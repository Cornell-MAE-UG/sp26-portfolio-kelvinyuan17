---
layout: project
title: "Engineering Ethics: The Boeing 737 MAX"
description: "An ethical analysis of safety-critical design, commercial pressure, pilot training, and regulatory oversight using the Luegenbiehl framework."
image: /assets/images/737max.jpeg
imagealt: "Illustrative aircraft silhouette on a technical grid"
technologies: [Systems Engineering, Risk Assessment, Engineering Ethics]
---

*By Kelvin Yuan | Engineering Ethics Case Study*

## Background

The Boeing 737 MAX case demonstrates how a failure in engineering can be the result of more than a single technical decision. The development of the MAX took place in a competitive commercial environment, where Boeing sought to offer a more fuel-efficient aircraft in response to the Airbus A320neo while maintaining commonality with previous 737 models. Larger LEAP-1B engines and changes to the aircraft's aerodynamic characteristics introduced new handling considerations. Boeing implemented the Maneuvering Characteristics Augmentation System (MCAS) to address particular handling characteristics through automatic stabilizer trim. [1, 2]

In the original design, MCAS relied on input from a single angle-of-attack sensor at a time, and erroneous sensor information could result in inappropriate activation. The system could activate repeatedly, while pilots were expected to recognize and respond to unexpected trim behavior. The Lion Air Flight 610 and Ethiopian Airlines Flight 302 accidents in 2018 and 2019 exposed the consequences of weaknesses across design, human factors, communication and certification. [1–3]

My analysis focuses on a question that extends beyond aviation: when an engineering team is under pressure to deliver a product on time and within budget, how should it respond when those goals conflict with public safety?

## Ethical Issues, Scope, and Evidence

In my initial analysis, I identified issues involving business incentives, regulator–manufacturer relationships, independent accident investigations, interdepartmental communication, pilot documentation, whistleblower protection, and the influence of deadlines on engineering judgment. I narrowed these issues to three themes: business versus engineering values, regulatory independence, and accountability after an accident. My later worksheet refined the first two themes into three specific pre-certification decisions. I address those decisions below and retain post-accident investigation as a related fourth question.

### Technical and material facts

- The MAX used larger engines in pursuit of improved fuel efficiency; the resulting handling considerations contributed to the introduction of MCAS. [1, 2]
- Original MCAS logic depended on one angle-of-attack input at a time, making erroneous sensor data a significant safety concern. [1, 2]
- Changes to MCAS during development expanded its operating envelope and control authority. [1, 2]
- Repeated activations and realistic pilot responses to multiple cockpit indications required more thorough consideration in safety assessments. [2, 3]
- The intended standard angle-of-attack disagreement alert did not function as expected on aircraft without a related optional feature, limiting the information available to some flight crews. [1, 4]

### Individual and organizational facts

Safety assessments relied on assumptions about how quickly and effectively pilots could recognize unexpected system behavior. These assumptions were consequential because pilots might encounter several alerts at once rather than an isolated failure in a controlled test. The NTSB subsequently recommended evaluating the combined effects of cockpit indications on pilot performance and addressing resulting gaps in design, procedures, and training. [3]

Boeing also pursued continuity with the previous 737 generation, including limiting additional pilot training. The MAX was certified through an amended type certificate, and the FAA delegated certain compliance activities through the Organization Designation Authorization (ODA) program. Delegation is not inherently improper, but the DOT Inspector General identified shortcomings in FAA oversight and communication. [1, 2, 4] The House majority staff investigation also identified substantial commercial pressure and deficiencies in disclosure of safety-related information. [2]

### Stakeholders and distribution of risk

| Stakeholder | Interests and responsibilities |
| --- | --- |
| Passengers and families | Safety, accurate information, and accountability; limited influence over technical decisions. |
| Pilots | Adequate training, reliable flight information, and effective control of the aircraft. |
| Airlines | Safe operations, fleet compatibility, training costs, and operational continuity. |
| Engineers | Technically sound design, professional integrity, and the ability to raise concerns. |
| Boeing leadership | Product safety, competitive performance, financial obligations, and program decisions. |
| FAA and other regulators | Independent technical oversight and protection of the traveling public. |

An important ethical issue is the difference between who makes decisions and who bears their consequences. A reduction in training costs may benefit a manufacturer and its customers financially, while an inadequately evaluated safety risk is borne largely by passengers and flight crews.

## Assumptions and Definitional Clarification

### Missing facts and reasonable assumptions

An ethical analysis should distinguish documented events from interpretations of why they occurred. My Week 8 worksheet identified the following uncertainties. The assumptions here are provisional, rather than claims about the intent of any particular engineer.

| Missing information | Reasonable working assumption and its limits |
| --- | --- |
| Exactly how MCAS was described in every meeting with the FAA | Presenting it as part of an existing system may have contributed to limited scrutiny; this does not establish what every regulator knew. |
| Why individual engineers accepted the certification decisions | Schedule pressure, organizational hierarchy, and incomplete information may have influenced decisions differently across teams. |
| Why the system's authority expanded | Engineers may have considered the design necessary to achieve handling requirements and believed the existing safeguards adequate. That belief would still require validation. |
| Why the intended standard disagreement alert did not work as planned and why its correction was delayed | A software implementation issue was involved; whether other business or organizational considerations influenced the response cannot be established from the worksheet alone. |
| How responsibilities were understood across Boeing and FAA teams | Delegation and fragmented information may have encouraged reliance on other reviewers. This is consistent with documented oversight weaknesses, not proof of deliberate concealment by all participants. |

### Value-laden terminology

My Week 9 worksheet examined five terms whose interpretation changes how the decisions are evaluated. The perspectives below are analytical examples, not quotations or claims that all stakeholders shared one view.

| Term | Manufacturer-oriented interpretation | Families' perspective | Regulatory perspective |
| --- | --- | --- | --- |
| Regulation | Requirements necessary to obtain certification | Rules that should prevent avoidable harm | Enforceable standards and oversight obligations |
| Safety | Demonstrating acceptable risk and compliance | Robust protection beyond a checklist | Safety established through evidence, testing and review |
| Duty | Delivering a competitive aircraft while fulfilling employer obligations | Putting passengers' lives first | Protecting the public through effective oversight |
| Engineering | Meeting technical, cost, and schedule objectives | Designing a system that protects people | Demonstrating that technical requirements and safety standards are satisfied |
| Training | Time and cost required to qualify crews | Preparing pilots for foreseeable emergencies | Establishing competency appropriate to the system |

These differences matter because compliance with minimum requirements is not necessarily equivalent to an adequate demonstration of safety. Similarly, training should not be evaluated solely as a financial cost; it is part of the system's ability to operate safely.

## Ethical Analysis

I use the ASME Code of Ethics as a professional framework for evaluating the decisions. Canon 1 prioritizes public health, safety and welfare; Canon 4 addresses loyalty to employers and avoidance of conflicts of interest; Canon 7 requires truthful, objective public statements. [5] These obligations need not normally conflict. In a safety-critical decision, however, employer loyalty cannot justify exposing the public to an inadequately addressed hazard. Truthful communication also supports public safety rather than competing with it.

### 1. Should Boeing have updated flight manuals and training to inform pilots about MCAS before entry into service?

**Yes.** The Boeing personnel responsible for flight documentation and training, together with relevant managers and FAA training authorities, should have ensured that flight crews understood the safety-relevant behavior of MCAS and how to recognize and respond to its malfunctions. Airlines would have faced potential additional training costs, and Boeing could have lost some of the commercial benefits of commonality with existing aircraft. However, pilots and passengers were the stakeholders exposed to the physical consequences of incomplete preparation.

This is a conflict between the employer-oriented responsibilities of Canon 4 and the public safety obligations of Canon 1. Canon 7 also supports accurate communication. The appropriate scope of training should have followed evidence from representative human-factors evaluations, not a predetermined commercial target. If classroom instruction could not demonstrate adequate crew performance, additional practical or simulator training would have been justified. [2, 3]

### 2. Should engineers have accepted significant changes to MCAS without ensuring that the responsible FAA reviewers understood their safety implications?

**No.** The engineers and certification personnel responsible for change assessment should have documented the expanded system behavior, reassessed its hazards and communicated the changes through the applicable certification channels. The ethical concern is not that a design was modified; iteration is normal engineering practice. It is that safety-relevant changes require appropriate review, even when made within an existing system or delegated approval structure.

Canon 1 takes priority if pressure to maintain schedule conflicts with the need to investigate a hazard. Canon 4 requires engineers to serve their employers responsibly, while Canon 7 reinforces honesty where public statements are involved. An engineer with limited authority should document concerns and escalate them; those with approval authority should withhold sign-off if the evidence is insufficient. [1, 2, 4]

### 3. Should Boeing have pursued certification based on the existing 737 family primarily to reduce certification and pilot-training burdens?

**Only if the approach could independently demonstrate adequate safety.** Derivative certification can be a reasonable engineering and regulatory approach because unchanged designs have an established history and duplicating every assessment would consume resources. However, similarities in airframe or naming do not prove that a modified system behaves identically to its predecessor.

Boeing program leadership and FAA certification authorities should have required integrated assessment of the changed aerodynamics, control software, sensor dependencies and crew interaction. A more extensive review or a different certification strategy should have been considered if existing processes could not provide sufficient assurance. The question is not whether using an amended type certificate was inherently unethical; it is whether business benefits were allowed to determine the depth of the safety review. Canon 1 should govern that decision, with Canon 4 supporting legitimate cost and schedule objectives only within those safety limits. [1, 2, 4]

### 4. Should regulators have taken a more precautionary approach after the first accident?

**Yes, where available evidence left credible catastrophic risk unresolved.** The FAA and Boeing had responsibilities to investigate emerging risks, communicate findings and determine whether continued operation was justified. The FAA did take corrective action after the first accident, including issuing an emergency airworthiness directive; the ethical question is whether those measures provided sufficient assurance in light of what was then known. [1]

A decision to suspend operation carries substantial costs and disruption for airlines and passengers. Nevertheless, if the effectiveness of interim measures depends on uncertain assumptions about pilot recognition and response, the potential harm of continued exposure deserves greater weight. Independent accident investigation should remain separate from commercial incentives, and safety decisions should be updated as evidence changes. This judgment concerns the precaution appropriate to credible risk, not an assertion that officials already possessed all of the evidence later uncovered.

## Practical Constraints (Luegenbiehl Step 9)

The ideal decisions above assume that the people involved have sufficient knowledge, authority and resources to act. In practice, several constraints may limit individual agency.

| Constraint | How it could impede ethical action |
| --- | --- |
| Commercial and schedule pressure | Additional testing, training or certification could delay delivery and increase costs, creating incentives to accept existing assumptions. |
| Hierarchical pressure and job security | An engineer may fear professional consequences for challenging a decision supported by management. |
| Regulatory ambiguity and delegated authority | Reviewers may assume that another party has already assessed an interaction or accepted responsibility for a risk. |
| Information silos | Engineers responsible for individual subsystems may not understand the overall interaction between controls, sensors and flight crews. |
| Limited authority and expertise | Junior engineers may identify concerns without having sufficient authority or cross-disciplinary knowledge to resolve them. |

These constraints can help explain why individuals did not always take the ideal action. They do not make unresolved public safety risks acceptable, and organizations with greater authority have a greater obligation to remove barriers to responsible engineering.

## Prevention Strategies (Luegenbiehl Step 10)

### Individual level

Engineers should document safety assumptions, communicate changes to affected teams, and use hazard analyses and representative testing to challenge assumptions about the system. Training in professional ethics should include practical escalation scenarios: how to raise an unresolved concern, when to seek independent review, and when to decline approval. These practices address information gaps and uncertainty about individual responsibility.

### Organizational level

Manufacturers should establish independent safety review processes with the authority to delay a release. Safety-related changes should trigger documented reassessment, with explicit ownership across software, hardware, human factors and certification teams. Protected reporting channels and non-retaliation policies should make escalation possible without placing the entire burden on individual engineers. For this case, evaluating sensor redundancy, limiting inappropriate control authority, improving alerts, and validating pilot training together would be stronger than treating each subsystem independently.

### Systemic level

Regulators should retain independent scrutiny of high-consequence functions, clearly define when design changes require renewed review, and audit delegated approvals for conflicts of interest and incomplete information. International coordination and independent investigation can help prevent commercial or institutional incentives from determining safety conclusions. The goal is to make appropriate safety investment a consistent expectation across the industry rather than a competitive disadvantage.

## Conclusion

The main lesson I take from the Boeing 737 MAX is that engineering safety cannot be treated as a final compliance check. The case connects decisions about hardware, software, training, organizational structure and regulatory oversight. Even if individual teams meet their own requirements, the interactions between those teams and their systems can introduce risks that no one has adequately evaluated.

Cost, deadlines and competitive pressure are unavoidable parts of engineering. However, they should influence the selection of safe design alternatives, not determine whether an unresolved safety concern is acceptable. As a mechanical engineer, I see professional responsibility as extending beyond completing the design I am assigned: I must understand the assumptions behind it, consider how it interacts with the larger system, communicate uncertainty, and escalate concerns when the evidence does not support a safe release.

## References

1. U.S. Department of Transportation, Office of Inspector General. [*Timeline of Activities Leading to the Certification of the Boeing 737 MAX 8 Aircraft and Actions Taken After the October 2018 Lion Air Accident*](https://services.oig.dot.gov/library-item/37940). June 29, 2020.
2. U.S. House Committee on Transportation and Infrastructure, Majority Staff. [*Final Committee Report: The Design, Development & Certification of the Boeing 737 MAX*](https://democrats-transportation.house.gov/committee-activity/boeing-737-max-investigation). September 2020.
3. National Transportation Safety Board. [*Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance*](https://www.ntsb.gov/investigations/pages/dca19ra017-dca19ra101.aspx). Safety Recommendation Report ASR-19-01, September 2019.
4. U.S. Department of Transportation, Office of Inspector General. [*Weaknesses in FAA’s Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8*](https://www.oig.dot.gov/library-item/38302). February 23, 2021.
5. American Society of Mechanical Engineers. [*Code of Ethics of Engineers*, Policy P-15.7](https://www.asme.org/getmedia/3e165b2b-f7e7-4106-a772-5f0586d2268e/p-15-7-ethics.pdf).
6. Cornell University engineering ethics course materials: Week 7–9 activity worksheets and *Sample Responses for Luegenbiehl Framework Steps 9 and 10* (course handout).

*The cover illustration is an original schematic, not an engineering drawing of the 737 MAX.*
