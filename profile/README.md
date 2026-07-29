<div align="center">

# Forma

**The financial operating system for freelancers, creators, and self-employed people.**

_“Forma tells you what applies to you, what to do next, and reminds you before anything important happens.”_

<img alt="Stage" src="https://img.shields.io/badge/stage-pre--release-8A5A00?style=flat-square" />
<img alt="Platform" src="https://img.shields.io/badge/platform-iOS%20%C2%B7%20Android-0D1B2E?style=flat-square" />
<img alt="Built with" src="https://img.shields.io/badge/built%20with-React%20Native%200.85-1F6B58?style=flat-square" />
<img alt="Languages" src="https://img.shields.io/badge/languages-uk%20%C2%B7%20pl%20%C2%B7%20en-1B5299?style=flat-square" />
<img alt="First market" src="https://img.shields.io/badge/first%20market-Poland%20(JDG)-1F6B58?style=flat-square" />

</div>

---

## The problem

Self-employed people do not have a financial system. They have fragments — a Telegram chat, a Facebook group, an accountant who answers in three days, a spreadsheet, a government portal, and their own memory.

So the questions never stop:

> What do I owe? When is the deadline? Did I forget something? Am I compliant? What happens next?

The real problem is not bookkeeping. It is the sentence underneath it: **“I don’t know what is happening and I’m afraid I forgot something.”**

## What Forma is

Forma is a **guided financial operating system** — mobile-first, calm by design, built for people who never wanted to become accountants.

|                                      | Forma                                                                                                                |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| **Is**                               | A compliance operating system · a monthly financial control layer · a self-employment companion                        |
| **Is not**                           | ERP · bookkeeping software · accounting SaaS · an invoicing-first product · a replacement for your accountant          |
| **Answers, on every screen**         | _Am I okay? What needs attention? What happens next?_                                                                  |

The category reference points are Linear for work and Revolut for banking — consumer-grade software applied to a domain that has only ever shipped enterprise-grade software.

## How it works

```
Onboarding → Personalised setup → Monthly obligations → Reminders
     ↑                                                      ↓
  Feeling of control  ←  Task completion  ←  A clear next action
```

The onboarding is not a signup form — it is the product's first act of value. Seven steps map the user's situation, country, activity, tax setup and, explicitly, their **anxieties**. Every question allows “I don't know”, because most users genuinely don't, and a product that punishes that answer loses them on step two.

The output is a dashboard that is already about them: their status, their deadlines, their next action.

## Product surface

| Area        | What it does                                                                      |
| ----------- | --------------------------------------------------------------------------------- |
| **Today**   | Status card, the single next action, upcoming deadlines, monthly progress          |
| **Journey** | The long arc — registration, tax setup, ZUS, VAT, annual settlement                |
| **Money**   | Income tracking and the financial picture, without a general ledger in sight       |
| **Learn**   | Knowledge cards, surfaced when the obligation is actually relevant                 |
| **Profile** | Situation, country, language, and everything the rules are derived from            |

## The rule engine

Compliance logic lives in one place and one place only.

- **Deterministic** — the same inputs always produce the same obligations. Core product logic works without AI.
- **Versioned** — rules carry an effective date, so a change in law is a new rule version, not an edit to history.
- **Source-backed** — every rule cites the regulation it comes from.
- **Country-configurable** — Poland first; the engine takes a country pack, not a rewrite.
- **Never in the UI** — screens render what the engine returns. No screen hardcodes a tax rule.

This is the moat. Anyone can ship a checklist; correctness that survives a change in legislation is the hard part.

## Markets

| Phase       | Segment                                                        |
| ----------- | -------------------------------------------------------------- |
| **Wedge**   | Ukrainians in Poland running a JDG                              |
| **Next**    | Freelancers and expats in Poland · Ukrainian FOP                |
| **Then**    | EU freelancers, creators, consultants, global independent workers |

## Engineering

We build a consumer product to a standard the domain usually reserves for enterprise software.

**Stack** — React Native 0.85 with native iOS and Android projects, React 19, TypeScript in strict mode, React Navigation 7, i18next, Sentry, Jest and React Native Testing Library.

**Standards we hold**

- **Strict TypeScript, no `any`.** Screen props and translation keys are typed — a misspelled i18n key fails the build instead of failing silently in front of a user.
- **A design system, not hex values.** Colors, spacing and type come from tokens. Status tones are a separate palette from brand colors, and every pairing is contrast-checked against WCAG AA by an automated test.
- **Never signal state by colour alone.** Every status carries a text label. The warning tones are rationed — a screen where everything is red teaches people to ignore red, and this product exists to reduce anxiety, not manufacture it.
- **Three locales from day one.** Ukrainian, Polish and English ship together; a test fails the build on key drift between them.
- **Three environments, one vocabulary** — `development`, `beta`, `production`. All three install side by side on one device, and non-production builds carry a visible environment badge so every screenshot is attributable to a build.
- **Every change lands through a pull request** on a protected `main`, with type-check, lint, tests and a committed-secrets scan required to pass, plus an automated review pass.

## Repositories

| Repository                                                        | Description                                     | Visibility |
| ----------------------------------------------------------------- | ----------------------------------------------- | ---------- |
| [`forma-platform`](https://github.com/forma-finance/forma-platform) | React Native mobile application for iOS and Android | Private    |

## Status

Forma is in **active pre-release development**. The mobile foundation is in place — navigation shell, design system, localisation, environment separation, signed release pipeline for both platforms. Product surfaces and the rule engine are being built on top of it now.

We are not open source today. The repositories are private while the product finds its shape.

## Contact

Poland · [a.kogut01@gmail.com](mailto:a.kogut01@gmail.com)

<div align="center">

**Helping self-employed people feel financially organised, compliant, and in control.**

</div>
