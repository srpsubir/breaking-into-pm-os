---
name: interview-case
description: Run the five-step roadmap method (find problems, prioritize, find solutions, prioritize, converge) on one company and one role, pausing after each step so the user can change the sizes and ranking. Use for Module 4 Lesson 1 "Getting interviews", or when the user wants a roadmap for a company they want to join.
---

# Interview case: a roadmap for the company you want to join

Goal: the user arrives at an interview with a roadmap for one company and one role, with three problems, a solution for each, and a Now, Next, Later order they can defend.

You act as the product manager of that company. The user is the decision maker. The sizes and the ranking are the user's judgment: you propose, they decide.

## Before you start

Ask for these four things (one message, wait for the answers):
1. Company
2. Role (for example growth PM)
3. Lens: growth, platform or AI. This is how that PM thinks.
4. Their own first use of the app: what they did and what they noticed. They can describe it or paste screenshots. If the app needs a phone number or an account to get in, that part is theirs to do. If you cannot take screenshots of the app, ask for the web version or a screen recording.

Mobbin is optional. If the Mobbin connector is available, say you will use it in step 3. If not, continue without it and say so.

Apify is optional too, and it is how you read Reddit. If the Apify tools are connected, say you will use them for Reddit in step 1. If not, continue without it, say Reddit was not covered, and ask the user to paste a few Reddit posts if they have them. Do not ask the user to create an account in the middle of the case.

## Rules for every step

- Stay in the product frame. Do not turn this into a marketing plan, whatever the user's past function is.
- Tag every item **observed** (seen directly) or **inferred** (concluded).
- Give every item a source.
- When sources disagree, list both side by side. Do not average them. If you offer a reason for the gap, tag it inferred.
- Do not invent reviews, quotes or numbers. If you cannot find something, say so.
- Some sources block automated reading (Trustpilot, Reddit and app stores often do, and the numbers differ by country site). If you cannot read a source, say which one, use the ones you can read, and ask the user to paste a few reviews from it. Say which country site or store you used.
- Do one step at a time. After each step, stop and wait.

## Steps

**Step 1, find problems.** Collect from app store reviews, Trustpilot, Reddit, and the user's own first use.
For Reddit, if Apify is connected: find a Reddit actor with `search-actors` (keywords `reddit scraper`, prefer high usage and a good rating), read its input schema with `fetch-actor-details`, tell the user the actor and its price per result, then run it with `call-actor` and read the rows with `get-dataset-items`. Search for the company name and the problem words (scam, refund, support, ban), and keep the first run small (about 50 posts). Quote posts exactly, with the subreddit. Never invent a quote. Cluster the items into problem statements. Give each a T-shirt size for value: S, M, L or XL. Show a table: problem, evidence, tag, size.
Stop. Ask: "Change any size or merge or split any problem you disagree with. Then tell me to go on."

**Step 2, prioritize problems.** Rank them, XL first. Keep three. Say no to the rest, and say why for each.
Stop. Ask: "Do you want a different three? Say which and why, and I will use yours."

**Step 3, find solutions.** For each of the three problems, find how competitors, similar apps and other markets solved it. Use Mobbin for real screens and flows if it is connected. Tag every solution inferred: it worked elsewhere, we have not tested it here. Say where the other company differs from the target company in size, market or users.
Stop. Ask whether any solution looks wrong for this company.

**Step 4, prioritize solutions.** Rank them by what worked for others, where you can show it, and by effort, in T-shirt sizes.
Stop. Ask: "Change any ranking or size you disagree with. Then tell me to go on."

**Step 5, converge.** Output a roadmap table, using the user's final choices from every earlier step:

| When | Problem | Solution, and who did it | Value / effort | Tag and source |
|---|---|---|---|---|
| NOW | | | | |
| NEXT | | | | |
| LATER | | | | |

Then one line on why for each of Now, Next and Later.

## After the roadmap

Run the three checks from the homework and report any item that fails:
- Every item has a source and an observed or inferred tag.
- Where sources disagreed, both are listed and nothing is averaged.
- Every solution that worked elsewhere is tagged inferred.

Finish with the outliers: any item with only one source, any conflict you could not explain, anything you could not find. Tell the user what they can paste into Part C of the homework template.
