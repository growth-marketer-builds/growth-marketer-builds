# Growth and go-to-market leader for AI, fintech, crypto and B2B SaaS

I lead marketing, growth and go-to-market (GTM). Each of these tools fixes a problem I kept running into on the marketing side: copy stuck for days in compliance review, AI assistants telling customers the wrong things about a brand, and bookings plans that reach the board as one number with no odds. I built all three with Claude Code in December 2026 to show how I work: start from the buyer, prove every claim, and ship. Every commit is public.

**What the work shows**

- **A buyer for every product.** Each tool starts from a job a named team is paid to do, and says who it is for.
- **Proof before claims.** Every rule links to its source, every number is tested, and anything a tool cannot check is handed back, never passed.
- **Fast with AI, and checked.** Three products, over 7,500 automated tests, and an accessibility check (WCAG 2.2 AA) on every change.

| | Who it is for | What it does |
| --- | --- | --- |
| **[FairPromo](https://growth-marketer-builds.github.io/fairpromo/)** | CMOs and compliance teams at fintech, crypto and investment firms | Flags what a regulator would likely pick on, with the rule, the source and a one-click fix |
| **[FairAnswer](https://growth-marketer-builds.github.io/fairanswer/)** | CMOs and growth teams at brands customers ask AI about | Checks what ChatGPT says about you against your facts, and finds the line on your site to fix |
| **[FairPipeline](https://growth-marketer-builds.github.io/fairpipeline/)** | CMOs, CROs, CFOs and founders | Turns a bookings plan into odds across 4,000 scenarios and tests it against your own deals |

## FairPromo: catch what a regulator would likely flag, before you hit send

[![FairPromo's cover: the headline, four features (every flag shows its rule, fix it in one click, built for sign-off, never a false all-clear) and the real page cycling through a LinkedIn post, a newsletter, a video script, a blog, a press release and a web page from example firms, each marked up with numbered problems and dashed lines where a warning is missing. Along the bottom, the rules it checks by market, from FCA UK to AI and ad claims in every market, light up for each example](https://github.com/growth-marketer-builds/fairpromo/raw/main/docs/images/showcase.gif)](https://growth-marketer-builds.github.io/fairpromo/)

Paste an ad, post, email or script. FairPromo checks it against 296 rules from nine markets, names the rule and its source for every flag, and rewrites the line in one click.

- **Every rule is public,** linked to its official source, across the UK, US, EU, Canada, Singapore, Hong Kong, Australia, the UAE and Saudi Arabia
- **It never signs anything off.** A line no rule could read is marked "Not fully read", and a clean check reads "No rule matched. This is not a sign-off."
- **Tested on real cases:** UK and US ads that regulators ruled on, with every gap found kept as a test
- **Built for the review loop:** a Word file with tracked changes for legal, and a GitHub Action that fails a pull request on risky copy

**[Try FairPromo](https://growth-marketer-builds.github.io/fairpromo/)** · [How it was built and tested](https://github.com/growth-marketer-builds/fairpromo)

## FairAnswer: find out what ChatGPT gets wrong about you, then fix it on your own site

[![FairAnswer's cover: the headline, four features (checks every line, finds where it came from, fixes and re-tests, nothing waved through) and the real page stepping through five example brands, a software company, a crypto exchange, a bank, a payments app and a wealth manager, each with an assistant's answer marked up beside the brand's own facts. Along the bottom, the assistants it reads answers from and what it catches](https://github.com/growth-marketer-builds/fairanswer/raw/main/docs/images/showcase.gif)](https://growth-marketer-builds.github.io/fairanswer/)

Paste what an AI assistant told a customer. FairAnswer checks every line against your facts, finds the line on your own site that disagrees with them, drafts the fix and re-tests the page.

- **Catches what costs you customers:** wrong prices, risky claims, missing risk warnings, and answers that recommend a rival instead of you
- **Honest by design:** a line it has no fact for comes back "Not checked", never waved through
- **Tested on real answers:** 65 ChatGPT, Claude and Gemini answers about real companies, each checked by hand (the companies are not named, to be fair to them)
- **Can run every week** in GitHub Actions with your own AI keys, and fails the run on a must-fix answer

**[Try FairAnswer](https://growth-marketer-builds.github.io/fairanswer/)** · [How it was built and tested](https://github.com/growth-marketer-builds/fairanswer)

## FairPipeline: see the odds of hitting your new bookings target

[![FairPipeline's cover: the headline, four features (the odds not one number, your plan against your history, a board room that shows its working, one page for the meeting) and the real tool stepping through an example company: the 75% chance of hitting its target with a bad year, the middle and a good year, its channels, when the money lands, what moves the odds most, two what-ifs, a board room challenge and the board page. Along the bottom, the CRMs it reads deals from and what it shows](https://github.com/growth-marketer-builds/fairpipeline/raw/main/docs/images/showcase.gif)](https://growth-marketer-builds.github.io/fairpipeline/)

Give each channel a lowest, a likely and a highest number. FairPipeline tries 4,000 scenarios for your year and shows the share that hit the target.

- **The odds, not one number:** a bad year (P10), the middle (P50), a good year (P90) and the month you pass the target
- **Your plan against your history:** reads a deals export from HubSpot, Salesforce, Pipedrive, Close or a spreadsheet. In the example, a plan at 75% falls to 18% on the company's own deals.
- **A board that shows its working:** a simulated CFO, CEO, CRO, investor and buyer each challenge a number, and every challenge shows the odds before and after
- **One page for the meeting:** a commit number, the target and a stretch, ready to print

**[Try FairPipeline](https://growth-marketer-builds.github.io/fairpipeline/)** · [How it was built and tested](https://github.com/growth-marketer-builds/fairpipeline)

---

All three run in your browser, with no sign-up and no server. Nothing you type leaves the page unless you add your own AI key.
