# Term 2 - Week 14
Week: 14
Period: 7 – 13 December 2026
Goal: Goal 2 – ISO 27001 and information security

## What I worked on this week
I reviewed ISO/IEC 27001, focusing on the structure of the standard and Annex A. I looked at the four categories of controls: organisational, people, physical and technological. I noted that Annex A contains 37 organisational controls, 8 people controls, 14 physical controls and 34 technological controls.

Within these four themes, I identified which controls are relevant to Live Call Guard, such as asset management, access control, logging, incident management and supplier management.

I also wrote a summary of the standard. It is included under the Evidence heading.

## What I produced
[Summary of ISO/IEC 27001:2022](https://github.com/KadirGuclu1/AI4G-portfolio-Kadir/tree/main/Term%202/Week%2013/files)

## What I learned
I learned that ISO 27001 is not a checklist that you complete once, but a management system for information security. Annex A contains 93 concrete controls, divided across four themes. The standard does not prescribe a specific technical solution; you have to justify which control fits which risk.

For my project, it became clear that I can use the controls as a list of measures in my risk assessment. For each risk, I will be able to link one or more Annex A controls. That makes my analysis more concrete than simply saying "we will take a measure".

## Learning goals
Goal 2: I can explain how ISO 27001 structures information security and how I can apply Annex A controls to the risks of Live Call Guard.

## What was difficult?
The most difficult part was that many of the 93 controls in Annex A look similar and are written in abstract language. It was sometimes hard to decide which control applied to which risk in Live Call Guard. I solved this by grouping the controls into the four themes and by focusing only on the controls that were relevant to my project, such as asset management, access control, logging and supplier management.

A second difficulty was that ISO 27001 does not specifically address AI risks. I noticed that I could use the standard for the general security structure, but not for risks such as prompt injection. That made me realise that I also need OWASP and NIST for the AI-specific part of my risk assessment.

## Where did I use AI?
I used AI to ask which chapters are important for the group assignment. I then checked the content myself in the standard. I did not put any confidential data from the group or from Live Call Guard into an AI tool.

## Next week
Next week, I will read two additional frameworks: the NIST AI Risk Management Framework and the OWASP Top 10 for LLM Applications.

I am reading these because ISO 27001 covers general information security, but it does not specifically address AI risks such as prompt injection or unreliable model output. The NIST AI RMF will help me understand how to structure AI risk management around four functions: Govern, Map, Measure and Manage. The OWASP Top 10 for LLM Applications will help me identify concrete AI-specific threats, especially prompt injection (LLM01) through spoken input in Live Call Guard.

After reading both frameworks, I will use them in my risk assessment. OWASP will provide the AI-specific threats, while NIST will help me structure the governance, testing and monitoring of those risks.

### Checklist
- [ ] This week's files are in this folder
- [ ] This README is filled in
- [ ] I updated the progress log in `Term 1/Learning Goals/` if I moved a goal forward
