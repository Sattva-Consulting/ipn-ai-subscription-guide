# IPN AI Subscription Guide

A self-service page for small and mid-size Indian NGOs on the [India Partner Network](https://www.indiapartnernetwork.org/). An NGO answers three to five questions (budget, computer-using staff, office suite, nonprofit approval and FCRA status) and gets one clear recommendation for general-purpose AI subscriptions (Gemini, Copilot, Claude and ChatGPT), sized to its team and budget at nonprofit prices.

**Live page:** https://sattva-consulting.github.io/ipn-ai-subscription-guide/
**In Hindi:** https://sattva-consulting.github.io/ipn-ai-subscription-guide/?lang=hi

## How it works

The whole tool is one file, `index.html`. All prices, rules and text sit in a `CONFIG` block near the top of its script, and the page uses no AI and sends none of the user's answers anywhere. English and Hindi are both built in.

## Updating

Prices and eligibility rules are checked monthly against official vendor pages. Each update changes the `CONFIG` block, updates `lastUpdated`, and is committed with the version number and a one-line summary (for example "v22: ..."). The full decision log, test scenarios and changelog are kept separately by the owner.

Maintained by Sattva Consulting for the India Partner Network. The guide is a starting point only; see the disclaimer on the page.
