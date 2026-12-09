# AI Event Planner — The Agent Trio

An AI Event Planner web app built at PromptWars x Syntax Squad (9 Dec 2026). Enter event type, date, budget and guests — three AI agents (Mastermind, Workhorse, Devil's Advocate) work as a team to create a verified schedule, exact budget split and checklist.

## Live demo
[LINK](https://ai.studio/apps/d726a0db-7132-468b-a5fe-847be572797b)]

## How it works
- Mastermind breaks the event into workstreams and assigns tasks
- Workhorse builds the day-of schedule, budget split and checklist
- Devil's Advocate audits the plan, finds risks and auto-fixes them

## How to run
Open ai-event-planner-agent-trio.html in a browser — no server or API key needed.

## Prompts used
Built with Google AI Studio (Gemini) using this prompt:
"Build a single-file HTML web app: AI Event Planner — The Agent Trio. The user enters event type (College Fest, Workshop, Birthday Party, Wedding, Corporate Meetup), event date, total budget in ₹, number of guests. Pre-fill sample values (College Fest, budget ₹50,000, 200 guests). When the user clicks Generate Plan, show three AI agents working as a team, one after another with short animated status: 1. Mastermind — breaks the event into steps and assigns them. 2. Workhorse — completes each step and produces the outputs. 3. Devil's Advocate — checks the plan for mistakes and risks, shows 2-3 issues found, fixes them, and shows the revised final plan with a checked badge. Outputs: event summary card, schedule/timeline, budget split table with progress bars (total exactly equals the entered budget), checklist with checkboxes. Clean modern design, dark theme, mobile-friendly, all UI text in English. One single HTML file, no server needed."

Built at PromptWars x Syntax Squad, 9 Dec 2026.
