---
name: linkedin-prospecting-government-buyers
description: Find government buyers that are likely to buy soon from Sell to State tender and award data (planned notices, contracts near renewal, regular purchases, technologies in past contracts, new buyers of a competitor), and suppliers that just won a contract and may need subcontractors. Then find the people at each buyer on LinkedIn and draft and send approved messages with Grip. Use when the user wants to prospect public-sector accounts on LinkedIn, engage government buyers before a tender, build a list of people at agencies, or run outreach to public buyers from Claude or another agent.
---

# LinkedIn prospecting for government buyers (Sell to State + Grip)

The flow: buyers from procurement data -> people at each buyer -> warm paths -> drafts -> the user approves -> Grip sends. Stop the outreach to a buyer when it opens a tender in the same subject.

Guide with the reasons and the rules: https://www.selltostate.com/blog/linkedin-prospecting-government-buyers/

## Access

1. Sell to State: the MCP server https://app.selltostate.com/api/mcp (OAuth), or the Claude connector from the Claude directory. Call `whoami`; `active` must be true for winners, amounts and notice links. REST fallback: https://app.selltostate.com/api/v1 with the header `x-api-key` from `STS_API_KEY` (see the `sell-to-state-api` skill). No plan: https://app.selltostate.com/plans.
2. Grip (https://trygrip.io): connect it to the same agent through its MCP connection or API. Use Grip for people search by title and company, warm paths across the team, job changes, drafts, invitations, messages and campaigns.
3. Without Grip, do steps 1 and 2, then give the user a table of buyers, roles and facts to search on LinkedIn by hand. Do not drive LinkedIn through a browser session or a scraper: the LinkedIn User Agreement (section 8.2) does not allow it.

## Ask the user first

- What they sell (or their website), and one proof: a past customer type, a result, a certification.
- The countries.
- The signals to use (default: all of step 1).
- The roles to reach (default: the table in step 3).
- Competitor names, for step 1e.

## Step 1: pick the buyers

Run each signal, keep the evidence (`source_url`, date, amount) for every buyer, and merge the results into one list. A buyer with two signals goes first.

a. Planned notices: the buyer asks for market input before a tender (UK preliminary market engagement and pipeline notices, Colombian requests for information).
   MCP `search`: `{"scope": "tenders", "q": "<subject>", "country": "<slug>", "lifecycle": "planned", "published_days": 180}`.
   Other countries do not tag these notices. Search the notice text for the local term with `published_days: 90`: "Markterkundung" or "Vorinformation" (Germany), "consulta preliminar" (Spain), "sourcing" (France), "market sounding" or "expression of interest" or "request for information" (English-language countries).

b. Contracts near renewal: awards in the subject from 2 to 4 years ago.
   MCP `search`: `{"scope": "tenders", "q": "<subject>", "country": "<slug>", "lifecycle": "awarded", "year_min": <this year - 4>, "year_max": <this year - 2>}`. Each hit has the buyer and the winner in `sub`, the `amount`, the `year`, the `slug` (the tender id) and `source_url`.
   `get_tender` (`id` = the hit `slug`, `country`) gives the award date. The contract term is in the official notice: open `source_url` and read it. End date = award date + term. Keep the contracts that end in the next 6 to 18 months. If you cannot read the term, use the cycle from 1c and say that the date is an estimate.

c. Regular purchases: the same buyer buys the same subject every few years.
   For each buyer from 1b, call `search_awards` with `{"country": "<slug>", "agency_slug": "<buyer slug>", "year": <year>}` for each of the last 6 years, and keep the rows whose description matches the subject. Two or more awards with a gap of 2 to 4 years make a cycle. Next date = last award + the usual gap.

d. A technology in past contracts: the buyer named a product that the user replaces, supports or connects to.
   MCP `search`: `{"scope": "tenders", "q": "\"<product name>\"", "country": "<slug>", "lifecycle": "awarded", "date_days": 1095}`. Search reads the notice text in 40 countries; elsewhere it reads the title, the buyer and the winner.

e. New buyers of a competitor: the buyer just chose a supplier in the user's field.
   MCP `search` with `{"scope": "suppliers", "match": "name", "q": "<competitor>"}` -> the `slug` and `country`. Then `search_awards` with `{"country": "<slug>", "supplier_slug": "<slug>", "awarded_days": 365}`, and again with `year` for each of the 3 years before. (`awarded_days` in `search_awards` takes 7, 30, 90 or 365.) A buyer in the first list and not in the others is new for the competitor.

f. Winners that may need subcontractors: a supplier that just won a large contract in the user's field and region.
   MCP `search`: `{"scope": "tenders", "q": "<subject>", "country": "<slug>", "lifecycle": "awarded", "awarded_days": 120, "amount_min": <value>}`. The winner is the second part of `sub`. The winner is a private company: the open-tender check below does not apply to it.

Leave out every buyer with an open tender in the subject: MCP `search` with `lifecycle: "open"`, `q: "<subject>"`, `country`, and keep the hits whose `sub` starts with the buyer name. Tell the user which buyers you left out and why.

Show the list (buyer, country, signal, evidence, timing) and ask the user to confirm it before step 3.

## Step 2 (optional): people who ran a past contract

1. From the 1b search (add `"amount_min": <value>`), pick the large awards in the subject: buyer, subject, value, year.
2. The people to find: those who worked at that buyer in that year, in the team that owned the purchase, and who now work at another public buyer or at a supplier of one.
3. Search LinkedIn by past company and title. If Grip cannot filter by past company, ask the user for a Sales Navigator export (past company filter) and import it into Grip.

## Step 3: find the people at each buyer

Use Grip people search with the buyer name as the company and these titles:

| Role | Why |
|---|---|
| Service owner, programme or project lead in the subject | Owns the problem and the budget request |
| Category manager or commercial lead | Chooses the route to market: framework, open tender, lots |
| Head of procurement | Owns the procurement pipeline |
| Chief digital, information or technology officer (IT subjects) | Owns the strategy and the standards |

Do not add the contracting officer named in an open notice. That person takes questions only through the official channel.

For a winner from 1f, search the winner as the company with these titles: contract or project manager, head of operations, supply chain or partnerships lead. The first message gives the award (value and date), the user's subcontract proof and one question about the delivery, for example local installers or capacity.

Then ask Grip which teammates know each person (warm paths) and which people changed jobs in the last 90 days. Show the table: person, title, buyer, signal, warm path.

## Step 4: draft

Connection request: no note, or one line about a context the person will recognise (their market engagement event, their published strategy).

First message after the person accepts:
- One fact from the buyer's own data, with its date (from step 1).
- One proof from the user.
- One question about the requirement that the person can answer in a line.
- No meeting request in the first message. No mention of how you found the person.
- Fewer than 80 words.

For step 2 people: name the project and the year as facts ("you were at <buyer> when it ran <project> in <year>"). Do not say that they led it unless their profile says so.

Show every draft. Send nothing until the user approves it. Change a draft only from the user's words.

## Step 5: send with Grip

- Put the approved people into a Grip campaign or send one-off messages. Grip sends one at a time inside the working hours and the daily caps of the account. A reply stops that person's sequence.
- Before each send day, run the open-tender check of step 1 again for every buyer in the campaign. If a buyer opened a tender in the subject, pause the people at that buyer and tell the user.
- Each morning, ask Grip who replied, who accepted and has no message, and who waits for an answer from the user.

## Rules

- Procurement rules: talk before the tender notice. After it, use only the channel that the notice names (UK Procurement Act 2023 s16-17, EU Directive 2014/24/EU Art. 40, US FAR 15.201(f)). Some US states and cities have a no-contact period ("cone of silence") until the award.
- Former officials: in the UK the Business Appointment Rules, and in the US 18 U.S.C. 207, limit some contacts with a former employer. Tell the user to check them before a message about the former employer.
- Give `source_url` (the official notice) for every fact that a message uses.
- Amounts are in the source currency. Do not add amounts in different currencies. A missing amount is "not published", not zero.
- Respect do-not-contact lists in Grip and from the user.
- On a Sell to State 402, show the message and the link, then stop. On a 429, wait `Retry-After` seconds.
- Credit the data: "Data: Sell to State (selltostate.com)".

More skills (open tenders, buyer research, competitor wins, alerts, API reference): https://github.com/getbeton/selltostate-skills
