# accessibe test: How to Check Your Website for ADA & WCAG Compliance for Free (accessScan vs aCe, and What the Results Won't Tell You)

If you searched "accessibe test," you most likely want one thing: a quick way to find out whether your website would pass an accessibility check. The fastest answer is accessiBe's two free testing tools, accessScan and aCe. Enter your URL, get results in seconds, and you'll know whether screen readers and keyboards can actually use your site. The catch, which most articles skip: a passing result does not mean your site is legally compliant, and a free scan fixes nothing by itself. This guide covers both tools, how to read the results, and what remediation actually costs if the scan finds problems.

> **Quick take:** accessScan and aCe are both free and take seconds. accessiBe itself states that most websites that haven't gone through remediation are probably not compliant, so expect the scan to find something. Paid remediation plans start at **$59/month** (or $490/year billed annually). 👉 [Run a free scan on your website](https://try.accessibe.com/nhnegj1mlx0q)

## Two ways to run the accessibe test for free

accessiBe, a web accessibility company that serves small businesses and large enterprises, offers two free auditing tools. They overlap in purpose but differ in how they deliver results, so it's worth knowing both before you pick one.

### accessScan: the quick status check

accessScan is accessiBe's free accessibility checker, promoted with the promise "Check if your website is accessible and ADA compliant in seconds." The flow takes three steps:

1. Enter your website URL into the search box.
2. Get results within seconds on whether your site is accessible or has barriers.
3. Have a free, comprehensive accessibility report delivered to your email inbox.

The report is downloadable and meant to be shared with stakeholders, which is why accessiBe requires an email address to deliver it. By accessiBe's own count, more than 650,000 scans are performed annually through the tool.

accessScan tests your site against eleven WCAG-based checks, grouped into six areas that determine whether screen readers and keyboards can genuinely use your site:

- **Missing page titles and language tags** — the basics a screen reader needs to read a page correctly
- **Buttons, menus, and tabs** — whether every interactive element works with a keyboard and is announced correctly
- **Forms, field by field** — whether fields carry the labels screen readers need to fill them out
- **Navigation and page structure** — whether screen readers can find navigation, main content, and breadcrumbs without paging through the entire site
- **Images and emphasized text** — missing alt text and emphasis styles that don't carry over to assistive technology
- **Lists and tables** — whether tables have proper headers so rows and columns read correctly

On security, accessiBe states that accessScan operates under SOC2 compliance. One gap worth knowing: the accessScan FAQ page lists the question "Does accessScan collect data from my website?" but publishes no answer text beneath it. You won't find a data policy answer for this specific tool on that page.

### aCe: the scored, shareable audit

aCe is accessiBe's second free tool, hosted on its own subdomain and positioned as a community service: "It's free and always will be." Instead of an emailed report, you enter any domain and get an immediate, detailed audit with a score for each test and elaborate explanations. The report is downloadable, and accessiBe explicitly says it can be handed to developers or accessibility providers to fully remediate the site.

Three details set aCe apart:

- **Privacy is stated outright.** aCe "does not collect data from your website" and is compliant with GDPR and CCPA. (That's aCe's own FAQ; it doesn't automatically extend to accessScan.)
- **Accuracy claim.** accessiBe says aCe uses its AI engines and API to deliver results "as accurate as manual accessibility testing," and that unlike tools that flag errors based on presets, aCe determines compliance status the way a human would. This is the vendor's own claim, not an independent verification.
- **Legislative coverage.** aCe judges compliance against WCAG, which is the technical standard adopted by the ADA, AODA, EAA, Israel's IS5568, and other laws.

### accessScan vs aCe at a glance

|  | accessScan | aCe |
| --- | --- | --- |
| Cost | Free | Free (stated "always will be") |
| What you enter | Your website URL | Any domain |
| What you get | Pass/fail-style result in seconds; full report emailed to you | Detailed audit with a score for each test, downloadable immediately |
| Report use case | Share with stakeholders to build an accessibility strategy | Hand to developers or an accessibility provider to fix issues |
| Privacy | SOC2-compliant security; the data-collection FAQ on the page goes unanswered | Stated no data collection; GDPR and CCPA compliant |
| Track record | 650,000+ scans per year (accessiBe's figure) | Powered by accessiBe's AI engines |

Running both takes under a minute. accessScan tells you whether a problem exists; aCe gives you the itemized, scored breakdown you'd actually hand to whoever does the fixing.

## How to read your results: the fine print that matters most

This is where most coverage of the accessibe test stops short, and it's the part that affects real decisions. accessiBe's own FAQ definitions are more cautious than its marketing headlines:

- **A "not accessible" result** means accessScan found accessibility barriers on the scanned page. It does **not** mean all barriers were detected.
- **An "accessible" result** means no significant errors or compliance violations were found. It explicitly does **not** mean the page is compliant with WCAG or the ADA.
- **No legal authority.** Both tools state they cannot be used to settle an accessibility lawsuit. What they provide is your compliance status as of the testing date, which accessiBe says can help you and your legal team decide on a course of action.
- **Audit only, no fixes.** Both are auditing tools. Neither remediates anything on your site.
- **Excluded issues.** accessScan's page carries the disclaimer: "No automated tool resolves every accessibility issue; results depend on your site and plan," with a link to accessiBe's Excluded Issues list. Read that list before you buy anything, because it defines what any automated solution won't cover.

Practically, this means a clean scan result is a good sign, not a shield. If you're scanning because of legal exposure, treat the report as a starting document for a conversation with your lawyer, not as evidence of compliance.

## What a scan won't fix, and what remediation costs

Both tools point to the same target: implementing WCAG 2.1 Level AA requirements. accessiBe's own ecosystem of paid solutions starts there. Here is the full accessWidget plan list as published on accessiBe's pricing page (USD; prices can change, so confirm the final number at checkout):

| Plan | Price (USD) | Traffic included | Key inclusions | Link |
| --- | --- | --- | --- | --- |
| Micro | $59/mo or $490/yr | Up to 5,000 visits/mo | accessWidget toolbar, scans and automatic fixes every 24 hours, accessibility report and documentation, help center, email and chat support | [See Micro](https://try.accessibe.com/nhnegj1mlx0q) |
| Growth | $179/mo or $1,490/yr | Up to 30,000 visits/mo | Everything in Micro, plus litigation support (claims portal and dedicated case manager), Google Analytics events, team accounts, AI accessibility assistant, replies within 2 days | [See Growth](https://try.accessibe.com/nhnegj1mlx0q) |
| Scale | $479/mo or $3,990/yr | Up to 100,000 visits/mo | Everything in Growth, plus a consultation with an ADA attorney (1 hour), yearly testing by accessibility experts, and custom widget fixes | [See Scale](https://try.accessibe.com/nhnegj1mlx0q) |
| Enterprise | Custom quote | Above 100,000 visits/mo | Everything in Scale, plus 5–10 attorney hours, on-demand expert testing, single sign-on, and a dedicated account manager | [Request Enterprise pricing](https://try.accessibe.com/nhnegj1mlx0q) |

Annual billing is meaningfully cheaper. Micro costs $218 less per year than paying monthly ($490 vs $708), Growth saves $658 ($1,490 vs $2,148), and Scale saves $1,758 ($3,990 vs $5,748).

Two limitations from the pricing terms that reviewers rarely mention: traffic is measured with Similarweb data averaged over six months, and **every subdomain needs its own plan**. If your store, help center, and blog live on subdomains, multiply accordingly. accessiBe's developer platform (accessFlow) and expert audits are priced on request rather than published.

accessiBe markets that with its AI-powered tools "you can start closing accessibility gaps in as little as 48 hours." That's the vendor's own figure, not an independently verified one.

## What critics say about overlay tools like accessiBe

Before you pay for any automated accessibility solution, you should know that overlays, which accessiBe's core product is, draw serious criticism from the accessibility community:

- In WebAIM's January 2021 survey of 758 accessibility practitioners, 67% rated overlays, plugins, and widgets as not very or not at all effective. Among respondents with disabilities, that figure was 72%.
- The National Federation of the Blind revoked accessiBe's sponsorship of its 2021 national convention, saying the company's behavior was harmful to blind people.
- The Overlay Fact Sheet, signed by contributors to the WCAG, ARIA, and HTML specifications, concludes that no overlay can bring a site into full conformance.
- An EcomBack analysis found that 24.9% of the 3,948 ADA website lawsuits filed in 2025 named sites that already had an accessibility widget installed.
- The New York Times reported in 2022 on blind users whose sites became harder to navigate after an accessiBe overlay was installed, including one shopper whose checkout and cart buttons became hidden from his screen reader. A court exhibit in the Murphy v. Eyebobs case stated that sole reliance on the product would not ensure full and equal access.

This doesn't make the free scans less useful. It means the decision you face after scanning, whether to fix accessibility at the source through manual remediation or to install an automated overlay, deserves more thought than a pricing page suggests. Manual remediation changes your actual code and stays put; an overlay sits on top of unchanged code, which is why removing it returns the site to exactly its previous state.

## A DIY supplement to the automated scan

accessiBe's own testing guidance suggests pairing the automated tools with two manual checks:

1. **Keyboard accessibility test.** Unplug the mouse mentally and navigate your site from top to bottom using only the keyboard, from navigation through every action.
2. **NVDA screen reader test.** NVDA is a free, open-source screen reader for Windows. Download it, browse your own site with it, and listen for missing labels, unreadable buttons, and broken page structure.

Ten minutes of listening to your own site through a screen reader tends to be more convincing than any report score.

## FAQ

**Are the scan results accurate?** accessiBe states that aCe delivers results as accurate as manual accessibility testing and that accessScan provides a reliable, comprehensive overview. Both are official claims; any automated tool can miss issues, and accessiBe acknowledges this by publishing its Excluded Issues list.

**Can I use the report to settle a lawsuit?** No. Both accessScan and aCe state they have no legal authority. They show your status as of the testing date, which may help you and your legal team choose a course of action.

**Do these tools collect data from my website?** aCe states it does not collect data from your website and complies with GDPR and CCPA. The accessScan page does not publish an answer to that question; accessiBe says accessScan's security and privacy are safeguarded through SOC2 compliance.

**What can't an automated test catch?** accessiBe's own disclaimer says no automated tool resolves every accessibility issue and publishes a list of excluded issues. Complex interactions, context-dependent judgments, and anything requiring real screen reader experience are where automated scans and human testing diverge most.

## Which path makes sense for you

If you only want to know where you stand, run both free scans and do the keyboard and NVDA checks. They cost nothing and answer the question directly.

If the scans find gaps and you want an automated solution: sites under 5,000 monthly visits fit Micro at $59/month; if litigation exposure is your main worry, Growth and Scale add a claims portal, a case manager, and attorney time. Larger organizations should request an Enterprise quote. Given the documented criticism of overlays, budget-conscious buyers may also want quotes for manual remediation before committing to a subscription.

Before you buy anything, confirm two things: the final price on the checkout page, and the Excluded Issues list. Then start with the scan itself: 👉 [Test your website for free with accessiBe](https://try.accessibe.com/nhnegj1mlx0q)
