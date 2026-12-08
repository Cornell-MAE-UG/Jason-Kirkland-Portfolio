---
layout: default
title: "Engineering Ethics in the Boeing 737 MAX"
subtitle: "MAE 4300 · Engineers and Society"
permalink: /projects/737-max-engineering-ethics/
image: assets/images/assets/images/737_max.jpg
---

# {{ page.title }}


![737 max plane image]({{ "/assets/images/737_max.jpg" | relative_url }}){: style="width: 550px"}


##### The Decision Before Entry Into Service

**Should Boeing and the FAA have required MCAS-specific simulator training before the 737 MAX entered service, even if it raised costs for airlines?** Yes. If the safety assessment depended on pilots recognizing and responding to a malfunction, Boeing and the FAA needed to show that crews could do so under realistic conditions.

The original Maneuvering Characteristics Augmentation System (MCAS) relied on one angle of attack sensor at a time. An erroneous reading could trigger repeated nose down trim commands. After the Lion Air and Ethiopian Airlines crashes, which killed 346 people, the NTSB found that crew responses differed from those assumed in the original safety assessment [1, 2].

##### Who Made the Decisions and Who Bore the Risk?

Boeing designed MCAS and developed training materials, while the FAA held certification authority and delegated some compliance findings. Airlines bore training costs, and crews and passengers bore the physical risk. The records show incentives to limit training costs. They leave uncertainty about what individual engineers knew and whether specific concerns reached someone who could act [2, 3]. Dated test records could show which version of MCAS reviewers evaluated. Meeting notes and sign-offs could show who received a concern and whether it was resolved. That distinction matters when deciding what an individual engineer could reasonably have done.

##### What Simulator Training Needed to Demonstrate

Crews should have practiced recognizing unintended trim amid simultaneous cockpit alerts and recovering in the time available. ASME Canon 1 puts public safety first, Canon 2 supports involving qualified flight controls and human factors specialists, and Canon 4 requires engineers to manage conflicts of interest [4]. Keeping costs low was a legitimate goal. Acceptable risk required both realistic evidence of crew performance and design safeguards that limited the consequences of an erroneous sensor input. For example, a simulator evaluation could give crews the conflicting indications and unexpected trim commands together, then measure how long it takes them to identify the problem and recover. If crews repeatedly struggled, Boeing would have grounds to revise the alerts, procedures, or system design and test the revised configuration again [1].

##### What Should Happen After an Engineer Reports a Hazard?

Boeing managers should have protected engineers who raised concerns in good faith and sent unresolved hazards to independent reviewers. Executives should have given those reviewers authority to pause internal sign off until the safety concern was addressed. The FAA retained the final certification decision. Canon 7 also calls for objectivity and truthfulness in public statements about safety [4]. An independent review should record the failure scenario, the evidence supporting the engineer’s concern, and the tests or design changes needed to close it. That record would make it clear who owned the decision and give regulators a basis for checking it.

##### Practical Constraints and Prevention

The Luegenbiehl framework connects barriers to preventive actions [5].

- **Individual.** Engineers may have limited information or fear retaliation. Give them a way to document and escalate hazards outside their reporting chain.
- **Organizational.** Delivery pressure can discourage delays. Give an independent safety team authority to pause internal approval and require documented resolution.
- **Systemic.** Delegation can blur responsibility. The FAA should specify which findings it reviews directly and require realistic crew testing where certification depends on pilot response [1, 2].

##### What I Would Require Before Approval

I would require MCAS specific simulator training for the original configuration and hold approval until the design vulnerability and assumptions about pilot response were addressed. Protected reporting and independent review would give unresolved concerns a clear path to someone who could act.

##### References

1. National Transportation Safety Board. *Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance*, ASR-19-01. September 2019.
2. U.S. Department of Transportation, Office of Inspector General. [*Timeline of Activities Leading to the Certification of the Boeing 737 MAX 8 Aircraft and Actions Taken After the October 2018 Lion Air Accident*](https://www.oversight.gov/reports/audit/timeline-activities-leading-certification-boeing-737-max-8-aircraft-and-actions-taken), AV2020037. June 29, 2020.
3. Cornell MAE 4300. *Boeing’s Fatal Flaw: A Comprehensive Report on the 737 MAX Crisis*. Week 6 course reading based on PBS FRONTLINE, Fall 2026.
4. American Society of Mechanical Engineers. [*Code of Ethics of Engineers*](https://www.asme.org/getmedia/3e165b2b-f7e7-4106-a772-5f0586d2268e/p-15-7-ethics.pdf), Society Policy P-15.7. October 2021.
5. Cornell MAE 4300. *Sample Responses for Luegenbiehl Framework Steps 9 and 10*. Course handout, Fall 2026.

<a href="{{ '/projects/' | relative_url }}" class="back-arrow">
  <i class="bi bi-arrow-left-circle-fill" aria-hidden="true"></i> Back to Projects
</a>
