# The automation model: how my co-op search runs as a business process

This page explains the process behind the tracker the way I would explain a process at work: what goes in, which steps a machine does, which steps a person does, what controls keep it honest, and what the numbers are.

![Animated workflow: scan, score, package, people, apply, learn](img/workflow.svg)

## The problem

A co-op search is a small operations problem. Postings open and close within about two weeks. Each one needs a tailored resume and cover letter, and the right people to talk to. Doing it by hand, I was copying the same details between tabs every day, and I was late to good postings.

## The process, step by step

| Step | What happens | Who does it | Control |
|---|---|---|---|
| 1. Scan | New postings and employer career pages are checked three times a day, in the morning, at midday and in the afternoon. | AI agent (Claude Code), on a schedule | Summer term and Canada only. Closed postings are marked "not available". |
| 2. Score | Each posting gets a 0 to 100 fit score from a rubric: role fit, my real skills, the term and priority employers. Under 40 is hidden. | AI agent, using a rubric I set | I chose what the score measures. I can see and change every score. |
| 3. Package | A one-page resume, a cover letter and a prep sheet are drafted for the posting. | AI agent drafts, a script checks, I review | Facts come only from one fact sheet I wrote. A script runs 12 checks (one page, no invented numbers, right email, file names). |
| 4. People | Three people are found for each job: one peer in the role, one alum from my school, one manager on the team. A short note is drafted for each. | AI agent finds and drafts | Notes are under 300 characters and use only true facts. Nothing is sent. |
| 5. Apply and reach out | I read the package, fix what I want, submit the application and send each note myself. | Me | No step in this system submits or sends anything. |
| 6. Learn | After each coffee chat, my notes go back in: what teams look for, which notes got replies, which skills postings ask for. | Me, with the agent filing the notes | Advice changes the rules. It never adds a claim about me. |

The loop then starts again with the next scan.

## What the numbers look like (measured Nov 14, 2026)

| Measure | Value |
|---|---|
| Postings scored | 570+ |
| Application packages built | 60+ |
| Contacts tracked | 140+ |
| Scheduled runs a day | 3 |
| Time saved | about 1 to 2 hours a day (my own estimate) |

One thing the data taught me: of my first 120 contacts, the people who replied were mostly alumni of my school and people in the same role. Recruiters with no link to me almost never replied. So the "three people per job" rule now starts with a peer and an alum.

## Where AI sits, and where it does not

- **AI does the repeatable steps:** reading postings, scoring against a rubric, first drafts, finding the right people, filing notes.
- **I do the judgment steps:** choosing what to measure, deciding which jobs are worth it, editing every draft, and every submit and send.
- **I can explain every part.** The rubric, the checks and the page code are all things I can walk through in an interview.

Tools: Claude Code (Anthropic's Claude models, including Claude Fable 5 for this page and the animation), one HTML page, and a small shared database.

## Controls, in plain words

1. **One source of facts.** Every document is built from a single fact sheet. If a number is not there, it cannot appear.
2. **Automated checks.** A script fails the package if the resume runs over one page, a figure is not in the fact sheet, or a placeholder is left in.
3. **A human gate.** Nothing is submitted or sent by the system. I review and send everything.
4. **Respect for the rules.** I read each employer's and portal's rules on AI before applying, and I say how I used it.
5. **Privacy.** This repo has no personal data, no contact names and no resume files. The sample data is made up.

## The same pattern at work

This is the pattern I would bring to a finance or operations team for any manual, repeated task, such as a weekly report or a month-end reconciliation:

1. **Intake:** collect the inputs on a schedule.
2. **Rules:** apply a clear rubric that the team owns.
3. **Draft:** let the tool prepare the first version.
4. **Check:** run automated checks against one source of truth.
5. **Sign-off:** a person reviews and approves.
6. **Log and learn:** keep a record and improve the rules.

The tool does the repeatable work. The person keeps the judgment and the accountability.

## How the resume part works

- Education first, one page, one sentence per bullet (action and result together).
- Only the summary, the skills order and the bullet emphasis change per posting. The facts never change.
- Each resume shows four things together, because that is what analyst teams told me they look for: SQL, dashboards, business and financial sense, and AI used well.
- Every document says where AI helped and what I did myself.

The resume builder is a separate project: [resume-builder-skill](https://github.com/BenShadabi/resume-builder-skill).

## What is not in this repo

The scheduled scan itself is not published, and the repo has no scrapers. Job sites have their own terms, and I do not want anyone to risk their account. You can add postings by hand or with a tool you are allowed to use.
