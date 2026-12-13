<H1> AI-Assisted Member Email Workflow: An AI Deployment Case Study</H1>

Programme: Women into Frontier Tech, AI Deployment Consultant Programme 
Period: October to December 2026
Client: An SME event and membership organisation (anonymised)

<H2> Overview </H2>

This repository contains an interactive portfolio documenting the design, build and handover of an AI-assisted member email workflow for a small and medium-sized enterprise (SME). The organisation runs a 12-month membership programme for more than 300 senior leaders, supported by a small part-time team.

The project demonstrates how a small organisation can deploy generative AI responsibly. Rather than introducing a new system, the AI was integrated into the tools the client already used. Its role was limited to sorting, checking and drafting emails, leaving critical decisions to the SME.

<H2> The problem </H2>

The client initially asked about adopting a new CRM. Discovery showed that the underlying problem was timing, not renewal. Routine member contact depended on staff noticing when it was due:

* Staff wrote every quarterly check-in, chaser and renewal email individually in Outlook.
* Staff then logged each sent email, and each reply received, in Notion by hand. Together, chasing members and logging contact took about 25 hours of team time each week, according to the client’s estimate.
* At-risk flags were only as reliable as that manual logging, so disengaged members could go unnoticed until renewal approached.
* Seven memberships were lost during 2026.

<H2> Approach </H2>

The work followed five evidence-led stages:

1. Discover. I led the discovery call with the client and classified each statement made as a verified fact, an interpretation or a gap, tracing every claim to its source. This analysis revealed that the client needed timely prompts to contact members and a shared view of what had been sent, rather than a new CRM.
2. Design. I mapped the membership year and traced each step, owner and rule to the client's own documents. I identified six conflicts in those documents and resolved them through 20 structured confirmation questions.
3. Build. Before introducing any AI, I mapped the process as four manual workflows and compiled a 16-page Workflow Rule Set.  I traced each rule to its evidence and flagged any rule involving personal or commercial data as sensitive.
4. Test. The final skill was tested twice each weekday against 22 fictional member records and about 35 test emails, with each test checked against its expected result.
5. Handover. A handover pack covered set-up, two run modes ("Drafts only" and "Send when clean"), a fallback to the manual process, and a clear list of decisions that remain with the client.

The resulting workflow uses the client's existing Notion, Outlook and HubSpot accounts. The AI-assisted workflow sorts incoming emails, checks each member's details and drafts outgoing emails using the client’s templates. The workflow pauses and alerts the team when it encounters sensitive information, missing or contradictory details, or a step without a template. It does the same when a member has not replied after two chasers.

<H2> Outcomes </H2>

* The client's Head of Operations accepted the workflow at the v1.0 demonstration on 1 December 2026.
* During testing, the workflow drafted every email from the client's own templates and automatically logged it in Notion.
* The solution required no new CRM and avoided a HubSpot upgrade of about £700 a month.



<H2> What I learned </H2>

Separate the need from the requested solution. The client's first request was a CRM, but the evidence pointed to timing, visibility and the burden of manual logging. Classifying each statement as fact, interpretation or gap prevented the design from following an untested assumption.

Understand the process before automating it. Mapping the flow chart by hand, step by step, exposed gaps and contradictions that would otherwise have been built into the system. If a process cannot be described manually, it is not yet understood well enough to automate.

Precision matters more than prompting. The hardest part of the build was not the AI itself. Whenever the model would have had to guess, the correct response was a clearer rule, a new stop condition or a question for the client, not a more elaborate prompt.

Responsible AI is largely a design discipline. Safety is built in through design decisions made at the outset: anonymised test data, restricted access, defined human decision points, and an explicit list of what the AI must never do. The guiding principle throughout was that the AI suggests and people decide.

Trust in automation is earned gradually. The workflow begins with checking every draft. As the client gains confidence, individual templates can move to automatic sending, one at a time. Equally, an honest handover that records what remains unresolved is as valuable as the build itself.

