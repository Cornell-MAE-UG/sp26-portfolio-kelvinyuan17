---
layout: project
title: "Engineering Ethics: The Boeing 737 MAX"
description: "An ethical analysis of safety-critical design, commercial pressure, pilot training, and regulatory oversight using the Luegenbiehl framework."
image: /assets/images/737max.jpeg
imagealt: "Aircraft illustration"
technologies: [Systems Engineering, Risk Assessment, Engineering Ethics]
---


## Background

Boeing developed the 737 MAX to compete with the Airbus A320neo while maintaining similarities with previous 737 models. Larger, more fuel-efficient LEAP-1B engines introduced new handling considerations, leading Boeing to implement the Maneuvering Characteristics Augmentation System (MCAS), which automatically adjusts stabilizer trim. [1, 2]

The original MCAS design relied on one angle-of-attack sensor at a time. Erroneous sensor readings could cause repeated inappropriate activation, while pilots were expected to recognize and respond to unexpected system behavior. The Lion Air Flight 610 and Ethiopian Airlines Flight 302 accidents in 2018 and 2019 exposed failures in design, training, communication, and certification. [1–3]

This case raises a broader engineering question: how should engineers respond when business objectives conflict with public safety?

## Ethical Issues and Evidence

My analysis focuses on three main themes: business versus engineering values, regulatory independence, and accountability following an accident.

During development, MCAS gained greater control authority, but safety assessments did not adequately account for repeated activation and realistic pilot responses to multiple cockpit alerts. The intended standard angle-of-attack disagreement alert also failed to function as expected on aircraft without a related optional feature. [1–4]

Boeing sought to minimize additional pilot training and certified the MAX under an amended type certificate. The FAA delegated certain compliance activities to Boeing, and subsequent investigations identified weaknesses in oversight, communication, and disclosure of safety-related information. [1, 2, 4]

The stakeholders include Boeing engineers and management, regulators, airlines, pilots, passengers, and their families. While Boeing and airlines benefited financially from reduced development and training costs, pilots and passengers bore much of the physical risk despite having little influence over design and certification decisions.

## Assumptions

Although investigations document significant shortcomings, the motivations and knowledge of individual engineers are not fully established. Competitive pressure, organizational hierarchy, and limited information may have influenced decisions. Engineers may also have believed that existing safeguards and certification processes were sufficient. These are reasonable assumptions, not proof of individual intent.

For this analysis, safety means demonstrating that foreseeable hazards are adequately addressed, rather than simply meeting minimum regulatory requirements. Pilot training is likewise part of system safety, not solely a business expense.

## Ethical Analysis

The ASME Code of Ethics provides a framework for evaluating these decisions. Canon 1 prioritizes public safety, Canon 4 addresses responsibility to employers and conflicts of interest, and Canon 7 requires truthful and objective public statements. [5] When business interests conflict with public safety, Canon 1 should take precedence.

### 1. Should Boeing have updated pilot manuals and training to include MCAS?

**Yes.** Boeing and the relevant training authorities should have ensured that pilots understood MCAS and could respond to its malfunctions. Additional training could have increased costs, but pilots and passengers should not have been exposed to inadequately evaluated risks to preserve commercial advantages. Training requirements should have been based on demonstrated pilot performance rather than predetermined cost targets. [2, 3]

### 2. Should engineers have accepted significant MCAS changes without ensuring adequate FAA review?

**No.** Engineers and certification personnel should have documented safety-related changes, reassessed potential hazards, and communicated their findings to the responsible FAA reviewers. Design iteration is normal, but significant changes require renewed safety evaluation. Engineers should escalate unresolved concerns, and those with approval authority should withhold approval when the evidence is insufficient. [1, 2, 4]

### 3. Should Boeing have pursued certification under the existing 737 aircraft family to reduce costs and training requirements?

**Only if adequate safety could be demonstrated.** Using an existing certification framework is not inherently unethical. However, similarities to previous aircraft do not guarantee that new systems behave safely. Boeing and the FAA should have assessed the interactions between changed aerodynamics, control software, sensors, and pilots. Business benefits should not determine the extent of safety testing. [1, 2, 4]

### 4. Should regulators have taken a more precautionary approach after the first accident?

**Yes, if credible catastrophic risks remained unresolved.** Although the FAA issued an emergency airworthiness directive, the effectiveness of interim measures depended partly on pilot response. [1] Regulators should have independently evaluated whether continued operation was justified and prioritized public safety over the financial and operational consequences of grounding aircraft. This judgment must be based on the evidence available at the time, not hindsight alone.

## Practical Constraints

The ideal ethical response can be difficult to achieve because engineers do not always have sufficient information or authority. Competitive deadlines can discourage additional testing, while hierarchical pressure and concerns about job security may discourage escalation. Delegated regulatory responsibilities and communication gaps may also lead teams to assume that others have addressed a particular risk.

These constraints help explain why individuals may not take the ideal action, but they do not justify leaving serious safety concerns unresolved. Organizations with greater decision-making authority have a greater responsibility to address these barriers.

## Prevention Strategies

- **Individual level:** Engineers should document safety assumptions, communicate changes, question inadequate evidence, and escalate unresolved concerns through appropriate channels.
- **Organizational level:** Manufacturers should establish independent safety reviews with authority to delay releases, require reassessment after significant design changes, and protect employees who raise concerns. Sensor redundancy, system authority, alerts, and pilot training should be evaluated together.
- **Systemic level:** Regulators should independently review safety-critical functions, clarify responsibilities within delegated certification programs, and strengthen oversight and international coordination.

## Conclusion

The Boeing 737 MAX case demonstrates that engineering safety extends beyond meeting individual technical requirements or obtaining regulatory approval. It requires understanding how design decisions, human behavior, organizational incentives, and oversight interact.

As a mechanical engineer, I believe cost and deadlines should guide the selection of safe design alternatives, not determine whether unresolved safety risks are acceptable. Engineering responsibility includes understanding the broader system, communicating uncertainty, and raising concerns when the evidence does not support a safe release.

## References

1. U.S. Department of Transportation, Office of Inspector General. [*Timeline of Activities Leading to the Certification of the Boeing 737 MAX 8 Aircraft and Actions Taken After the October 2018 Lion Air Accident*](https://services.oig.dot.gov/library-item/37940). June 29, 2020.
2. U.S. House Committee on Transportation and Infrastructure, Majority Staff. [*Final Committee Report: The Design, Development & Certification of the Boeing 737 MAX*](https://democrats-transportation.house.gov/committee-activity/boeing-737-max-investigation). September 2020.
3. National Transportation Safety Board. [*Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance*](https://www.ntsb.gov/investigations/pages/dca19ra017-dca19ra101.aspx). Safety Recommendation Report ASR-19-01, September 2019.
4. U.S. Department of Transportation, Office of Inspector General. [*Weaknesses in FAA’s Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8*](https://www.oig.dot.gov/library-item/38302). February 23, 2021.
5. American Society of Mechanical Engineers. [*Code of Ethics of Engineers*, Policy P-15.7](https://www.asme.org/getmedia/3e165b2b-f7e7-4106-a772-5f0586d2268e/p-15-7-ethics.pdf).
6. Cornell University engineering ethics course materials: Week 7–9 activity worksheets and *Sample Responses for Luegenbiehl Framework Steps 9 and 10* (course handout).
