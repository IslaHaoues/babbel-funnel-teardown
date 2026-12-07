# Babbel Web Funnel Teardown

A conversion audit of Babbel's US web subscription funnel for Spanish learners, from a Meta ad to checkout. Captured on an iPhone on 6 December 2026.

> **Part of a three-project experimentation series:** **1. Find the problem: funnel teardown** (this one) → [2. Test a fix: live A/B test](https://github.com/IslaHaoues/parlivo_ab_test) → [3. Read the result: A/B test analysis](https://github.com/IslaHaoues/landing-page-ab-test-analysis) · [All projects](https://github.com/IslaHaoues)

**Full report:** [Babbel-Funnel-Teardown.pdf](Babbel-Funnel-Teardown.pdf)

![Five key screens of the funnel: landing, quiz, email, paywall, checkout](images/funnel_overview.png)

## The problem

Subscription apps sell through web funnels: ad → landing page → quiz → paywall → checkout. Every screen loses some visitors. My goal was to find where this funnel creates friction and to plan a test that could fix the biggest problem.

## What I did

- Found a live Babbel ad in the Meta Ad Library (region: United States) and followed it, so I audited the pages that paid traffic actually sees.
- Walked the whole funnel on my phone as a Spanish learner and screenshotted every screen. I stopped at checkout without paying.
- Audited each screen through five lenses: clarity, friction, trust, price presentation and mobile.
- Turned the findings into 5 hypotheses, ranked them with ICE (Impact, Confidence, Ease) and wrote a full experiment brief for the top idea, including a sample size.

## What I found

The full report lists 12 friction points and 5 things the funnel does well. The quiz is well built (progress bar, easy answers, reviews matched to my answers). Most friction sits after it, and these are the four biggest problems:

1. **The paywall ignores the quiz.** It reflects none of my answers (travel, conversational, 30 minutes a day).
2. **Account creation comes before the price.** Name, email and password take three screens, and splitting email and password triggered an iPhone password pop-up.
3. **No Apple Pay or Google Pay at checkout** on an iPhone, only card and PayPal.
4. **The landing page's offer disappears.** It promised 33% off Lifetime, but the paywall's Lifetime card doesn't mention it.

![Landing page promising 33% off Lifetime next to the paywall with no discount shown](images/offer_mismatch.png)

## Top test idea

Add a short "Your Spanish plan" summary above the plans that reflects the learner's quiz answers.

- **Primary metric:** purchase rate per paywall viewer
- **Guardrails:** refund requests, checkout errors, page load time
- **Sample size:** about 31,250 users per group (62,500 total) to detect a 10% relative lift, at 5% significance and 80% power. That's about 3 full weeks at an assumed 25,000 paywall viewers a week.

I then built a version of this idea as a working test: a plan preview on a live landing page, with a 50/50 split and tracking. See [Parlivo: live A/B test](https://github.com/IslaHaoues/parlivo_ab_test).

## What I would test next

1. Confirm the sale offer on the paywall for visitors from sale ads
2. Put email and password on one screen
3. Move reviews and "every plan includes" above the plans
4. Add Apple Pay and Google Pay at checkout

## Notes

- I have no access to Babbel's data. The baseline conversion rate (5%) and weekly traffic (25,000) are labeled assumptions, not real figures.
- This is one path, one session, one device. Babbel may be running its own tests, so other visitors can see different versions.
- This is an independent portfolio project. I'm not affiliated with Babbel. One screenshot (S15) is left out because it showed personal data from my phone.

## Files

- `Babbel-Funnel-Teardown.pdf`: the full report
- `screenshots/`: every screen in order (S01 to S22)
- `images/`: the summary images used above
