# Groww Start

A working prototype for people aged 20 to 26 who have opened an investing account and do not know what to buy. It is a concept by Manas Garg. It is not a Groww product, and Groww has not endorsed it.

**Open it:** https://manasgarg-stack.github.io/groww-start/

## The bet

Someone who invests a second time within 30 days is much more likely to stay than someone who tries it once. That is an assumption, and Groww has the data to check it. The metric is the share of new users who make a second investment within 30 days.

## Where to look

1. **Day 32.** Tap "Skip setup and see day 32". The market has just fallen, and the home screen has to say something useful.
2. **Withdrawing at a loss.** On the same account, open "Moving out" and tap Withdraw. The app shows the loss in rupees, offers other options, and lets you withdraw anyway.
3. **First ₹100.** Set up as a new user. The basket screen shows how far ₹1,000 could fall before you pay.
4. **PM console.** Under You. It has the funnel, an experiment planner with sample sizes, feature flags, guardrails and what I do not know yet.

The Day button at the top skips ahead, so you can watch SIPs run and prices move.

## Choices

- One suggested basket for each goal, and the reason for it.
- New investors stop at risk level 4 of 6. There is no F&O in this mode.
- The app counts weeks invested, so trading more earns nothing.
- The pause before a withdrawal never blocks it.
- No cash for referrals.

## Running it

It is one HTML file with no build step. Open `index.html` in a browser. Your progress is saved in that browser only.

Money, prices, KYC and returns are simulated. The funnel and RICE numbers are my estimates. Nothing here is investment advice.
