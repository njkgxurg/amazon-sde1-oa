# Amazon SDE 1 Online Assessment: Format, the 70-Minute Coding Section, Real Question Types, and How to Prepare (Plus Which Prep Tool Is Worth Paying For)

Amazon's SDE-1 Online Assessment (OA) is the first gate for full-time and internship software roles. It tests coding, technical problem solving, and the Leadership Principles, takes **up to two hours** of uninterrupted time for full-time roles (about 90 minutes for internships), and its exact structure varies by country, so your OA email is the source of truth. Everything below breaks down what candidates actually saw in 2025–2026, the rules that get people locked out, and how to prepare, including a full comparison of paid prep options.

**Quick pick if you're short on time:** most SDE-1 candidates' real gap is recognizing *which* pattern a problem needs under time pressure, and AlgoMonster is built around exactly that, with pattern lessons, a decision flowchart, reusable code templates, and a free $0 tier you can test before paying. Subscription plans (monthly, quarterly, yearly) plus a one-time lifetime option are on its pricing page; a third-party comparison from August 2026 listed **Pro Lifetime at $189**. 👉 [Check AlgoMonster's current plans and prices](https://algo.monster?fpr=li69)

## AlgoMonster plans at a glance

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | Free content, limited AI Assistant usage, community support | $0 | None | [Try the free tier](https://algo.monster?fpr=li69) |
| Pro (subscription) | All Pro content: Core Patterns, Company Question Banks, AI Coding Interviews, Low-Level Design, Foundation, LLM Fundamentals, Agentic Workflows, plus free updates | Shown at checkout (three billing options) | Monthly, quarterly, or yearly | [See Pro subscription options](https://algo.monster?fpr=li69) |
| Pro Lifetime | Same Pro content, one payment, free updates to that content | $189 per an August 2026 third-party review; promos have discounted it further | One-time | [Check the lifetime price today](https://algo.monster?fpr=li69) |

Two things to verify before buying, because both changed during 2026: exact subscription prices and whether a promo is running. AlgoMonster's own promo page advertised a 50%-off sale on Pro Lifetime mid-year with an extra code at checkout, but that sale had a hard end date and is no longer current, so treat any price you see today as the only price that counts. Specialized partner courses (like Quant SWE Interview Prep) are sold separately and not included in Pro.

## What the OA actually contains

Amazon's official candidate page is clear on the rules but vague on structure: the OA for full-time roles may come in **one or two parts depending on the country**, each section is followed by an email telling you whether you advance (check your spam folder), and you should set aside up to two hours of uninterrupted time. Internship OAs take about 90 minutes.

Candidate reports from 2026 fill in the detail, with a caveat: Amazon tailors the OA, so treat these as variants rather than a fixed template.

**Variant A (SDE-1, reported April 2026):**

1. **Coding: two DSA problems, 70 minutes** (details below)
2. **Workplace Judgment / Situational Judgment Test**, about 15–20 minutes: realistic workplace scenarios testing Ownership, Earn Trust, Bias for Action, Customer Obsession, and when to escalate versus handle it yourself
3. **Business Case / Trade-off Evaluation**, about 10–20 minutes: statements like "prioritize on-time launch over feature completeness," where you pick which option better describes your judgment
4. **Work Style Assessment**, about 10–20 minutes: paired statements where you choose the one closer to how you actually work

**Variant B (SDE-1 intern, reported on LeetCode):**

1. Coding: two DSA problems, 70 minutes
2. Leadership Principles scenario round, 15 minutes
3. Workstyle Assessment, 60 minutes
4. Final survey, 5 minutes

The difference between these two reports is real, and it matches Amazon's own statement that the structure varies. What stays constant across both: the coding section is two problems in 70 minutes, and the behavioral material maps directly onto the Leadership Principles, which Amazon publishes for free.

## The coding section: what to actually practice

This is the section that decides whether you move on, and it's where prep pays off most. The difficulty band across recent reports sits at **LeetCode Medium to Medium-Hard**, favoring greedy, binary search, simulation, and constructive problems over exotic data structures.

Problems candidates reported in 2025–2026:

- **Min and max median of a subsequence of size k** (Easy–Medium): sort, take the smallest or largest k elements, read off the median. The trap is the median index arithmetic, plus edge cases like k=1, k equal to the array length, and all-identical elements.
- **Lexicographically maximum array using MEX** (Medium–Hard): greedy construction with a frequency map and a dynamically maintained MEX. One candidate's advice worth copying: trace a small example by hand before writing code.
- **Maximize zeros after prefix reduction** (greedy + simulation): one candidate passed only 10 of 15 test cases here due to TLE on large inputs, which tells you complexity discipline matters, not just correctness.
- **Warehouse shipment allocation** (binary search on sorted capacities + prefix sums): passed 15/15 with that approach.

Two habits separate pass from fail here. First, **edge cases**: Amazon's test suites routinely include single-element arrays, arrays where every element is identical, and very large inputs. A candidate who took the OA in April 2026 put it bluntly: a solution that handles the obvious inputs but breaks on the unexpected ones isn't a solution, it's a draft. Second, **time allocation**: roughly five minutes reading both problems, aim to finish the easier one within 25 minutes, and leave the remaining ~45 for the harder one. Skipping and returning is explicitly allowed.

Amazon's own Software Development Topics page lists what to review: your programming language, data structures, algorithms, coding, object-oriented design, databases, distributed computing, operating systems, internet topics, and general ML/AI. It also recommends practicing **outside an IDE**, because the OA runs in a browser-based environment.

If you've done a few hundred LeetCode problems and still freeze when a new problem appears, the issue is usually pattern recognition rather than knowledge. This is where AlgoMonster's approach differs from grinding a random problem list: it teaches a small set of repeating shapes (two pointers, sliding window, binary search variants), gives you a flowchart to map any new problem onto one of them, and provides templates so you write the code without fumbling syntax at minute 55 of a 70-minute section. Its library is advertised as roughly 48 reusable patterns (the site cites both 48 and 74 in different places, so check the current count), with 500+ lessons across 6 courses and 1,000+ illustrations. 👉 [See the pattern curriculum and try a lesson free](https://algo.monster?fpr=li69)

One honest limitation: Amazon's free resources are genuinely useful and cost nothing. The official OA Practice Test on amazon.jobs is unscored, the sample coding challenge hosted on HackerRank can be clicked through as many times as you want, and there are five official prep videos covering the Leadership Principles, a coding sample, and system design. Use those first. Paid prep earns its price after you've burned through them.

## Rules and gotchas that end runs early

Several OA rules are unforgiving, and none of them are about algorithms:

- **Your browser usage is logged.** You may use publicly accessible online resources like the Java Developer Kit or C++ STL documentation, but you may not open sites that require a login or access private repositories.
- **Pressing print screen terminates your session and locks you out.** This one rule has probably cost more offers than any wrong answer.
- Avoid copying and pasting; Amazon expects the code to be yours.
- Take it on a **laptop or desktop**. Amazon explicitly doesn't recommend phones or tablets.
- **The end-of-OA survey is required.** Skipping it delays your results and next steps. After submitting, a confirmation page should appear within two minutes; if it doesn't, close the browser and contact your recruiting contact. For two-part OAs, chase the completion email within 24 hours.
- One candidate reported a **5-day completion window** from the moment the OA link arrived, with the page nominally showing 5 hours 30 minutes of content but an expected actual completion of around 90 minutes. Don't let the link sit.
- If you need an accommodation, Amazon's ACAT (Applicant Candidate Accommodation Team) handles requests through your recruiting team.

## What comes after the OA (and why OA prep still pays off)

A full SDE-1 loop reported in April 2026 had four one-hour rounds after the OA:

1. **DSA round**: search in a rotated sorted array; a circular-array variant of Kadane's algorithm
2. **DSA + project discussion**: a conditional maximum-subarray-sum problem, Number of Islands, plus five behavioral questions on the Leadership Principles
3. **Hiring Manager round with a Gen-AI focus**: questions about your experience using generative AI tools and how you *verify the correctness of AI-generated code*, plus Lowest Common Ancestor and a small process-scheduling design question
4. **Bar Raiser round**: pure Leadership Principles, deep follow-ups, no technical questions

Two takeaways for your prep budget. The DSA difficulty in the onsite rounds is continuous with the OA, so the hours you spend on Medium-Hard greedy and binary search problems serve the whole pipeline, not just round one. And the Gen-AI discussion is now explicit: have real examples of using AI tools and a credible answer for how you check their output.

## AlgoMonster vs NeetCode: which fits an SDE-1 OA?

Both are self-study platforms; here's the verified difference.

|  | AlgoMonster | NeetCode |
| --- | --- | --- |
| Format | Illustrated, written lessons (the team states videos were "suboptimal for learning algorithms") | Video-first courses |
| Content volume | 500+ lessons, 6 courses, 3,000+ editorials | 200+ videos, 300+ problems, code in 8 languages |
| Core strength | Pattern drilling and fast recognition, with a decision flowchart | Explanation quality and breadth |
| Beyond DSA | Low-Level Design, LLM Fundamentals, Agentic Workflows, AI coding interview practice | System design, OOD, Python, SQL, full-stack |
| Free tier | $0 plan with free content and limited AI Assistant | Full free roadmap; free video solutions for every problem in its 150 and All lists |
| Pricing | Monthly/quarterly/yearly subscription plus lifetime (~$189 cited Aug 2026) | ~$119/year or a lifetime payment; auto-renew off by default |
| Extras | Inline AI-assisted IDE, speedrun drills, AI teaching assistant, Discord | Built-in editor with test runs, AI hints, Discord (Pro only) |

Pick by your actual bottleneck. If you write code fluently but misdiagnose which approach a problem needs, AlgoMonster's pattern-first written format is the more direct fix, and the lifetime plan is the cheaper long-term hold. If you're earlier in your journey, learn better from video, or want system design and Python under the same subscription, NeetCode covers more ground. If you haven't exhausted free material yet, buy neither yet: NeetCode's free roadmap and LeetCode's free problem set will carry most people through fundamentals. One caution that applies to both: neither watches you solve, so if your problem is live performance under pressure rather than knowledge, more content is the wrong purchase.

For Amazon specifically, AlgoMonster's company question banks and its AI coding interview practice map closely onto what the OA and the 2026 onsite loop are testing, including the newer Gen-AI angle. 👉 [Start with AlgoMonster's free tier and upgrade if the format works for you](https://algo.monster?fpr=li69)

## FAQ

**How long is the Amazon SDE 1 OA?** Officially up to two hours of uninterrupted time for full-time roles and about 90 minutes for internships. Candidate reports put the realistic completion near 1.5 to 2 hours across four sections.

**Can I look things up during the coding section?** Publicly accessible resources, yes (Amazon's own examples are the JDK and STL). Anything behind a login or a private repo, no, and your browser usage is logged.

**Can I take it on my phone or tablet?** No. Use a laptop or desktop.

**How hard is the coding section compared to LeetCode?** Recent candidates report Medium to Medium-Hard, weighted toward greedy, binary search, simulation, and constructive problems, with heavy edge-case testing.

**When do results come?** After each section you'll get an email about advancing (check spam). Complete the required survey or your results get delayed. If no confirmation page appears within two minutes of submitting, contact your recruiting contact.

## The short version

If your fundamentals are solid and your problem is speed of pattern recognition, AlgoMonster's pattern-flowchart-template system targets that gap directly; start on the free tier, and if the written format works for you, the lifetime plan has historically been the better value for anyone prepping beyond a single season. If you're still early, finish Amazon's free practice test and HackerRank sample first, then decide.

Before you buy anything: confirm today's price on the pricing page (promos change), check whether the current plan includes the AI interview practice and company question bank you'll actually use, and give yourself at least a week with the free material, since the OA rewards rehearsal in realistic conditions far more than it rewards extra content. 👉 [Check AlgoMonster's current plans](https://algo.monster?fpr=li69)
