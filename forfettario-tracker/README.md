# Forfettario Tracker · Product and brand case study

**My own product, designed end to end by Guido Interlandi.** A spreadsheet tool that tells Italian freelancers on the flat-tax regime (*regime forfettario*) how much to set aside for tax and social security on every payment they receive.

![Forfettario Tracker landing page and dashboard](media/01-hero.jpg)

**Live:** [forfettariotracker.it](https://forfettariotracker.it). The site and product are in Italian, like the audience.

---

## At a glance

| | |
|---|---|
| **Product** | Forfettario Tracker: a linked Excel and Google Sheets file (9 sheets) plus a landing page and a free *Lite* calculator |
| **Users** | Italian sole traders on the flat-tax regime: freelancers, consultants, creators, craftspeople and traders |
| **My role** | Founder and product designer. Problem framing, product logic, spreadsheet UX, brand and logo, landing page design, copy, pricing and launch |
| **Business model** | €19 one-time, VAT included, with the next year's update included and a 14-day refund. Checkout on Payhip |
| **Tools** | Figma, Excel and Google Sheets, Claude, Payhip |

## The problem

On the *regime forfettario*, tax (a 15% or 5% substitute tax) and INPS contributions are calculated on **cash received**, then paid months later in large balance and advance payments through F24 forms. Most freelancers don't know how much of each payment is really theirs, and many get a nasty surprise in June and November.

On top of that, there's a hard revenue limit: above €85,000 you leave the regime the following year, and above €100,000 you leave it immediately. People track this by hand, or not at all.

The question the product answers is one sentence: **"How much should I set aside from this payment?"**

## Key design decisions

### 1. A spreadsheet, not another subscription app

The obvious choice was an app with a login and a monthly fee. Research on the existing options showed subscription apps for this audience cost roughly €84–96 a year, and the people who need this most are small, price-sensitive and wary of sharing financial data.

- **Decision:** a single file that works offline in Excel and online in Google Sheets. No login, no mandatory cloud, no macros.
- **Pricing:** €19 once, so the value is obvious against a year of subscriptions.
- **Positioning line:** *"Un foglio che sembra un piccolo software"*, a sheet that feels like a small piece of software.

| How it works | The invoice register |
|---|---|
| ![](media/02-how-it-works.jpg) | ![](media/04-sheet.jpg) |

### 2. One number first: what to set aside

The dashboard leads with a single figure: the share of each payment to set aside (about 29% in the sample data). The breakdown comes after it: substitute tax, INPS and the next deadlines.

- **Invoice by invoice:** each row in the register shows its own set-aside amount, its status (paid, due, overdue) and the €2 stamp duty when it applies.
- **Cash basis built in:** nothing counts until the payment date is entered, matching how the regime actually works.

### 3. The threshold as a progress bar, and the logo

The revenue limit is the regime's biggest risk, so it became the product's visual signature: a progress bar towards €85,000 with a warning above €100,000.

- **Brand:** I carried the same idea into the logo. In the chosen "Soglia" (threshold) direction, the F is drawn as a progress bar.

| Features | Mobile |
|---|---|
| ![](media/03-features.jpg) | ![](media/07-mobile.jpg) |

### 4. Deadlines that do the date math

F24 payments follow rules people forget: 50/50 or 40/60 advance splits, fixed INPS instalments, quarterly stamp duty, and due dates that move when they fall on a weekend.

- **Decision:** a deadline calendar with a countdown, which moves weekend dates to the next working day automatically and shows the next five deadlines on the dashboard.
- **Editable parameters:** tax rates, INPS schemes (separate management, artisans and traders, with the optional 35% reduction) and thresholds sit in one settings sheet, so a new year's rules mean a parameter update, not a new product.

### 5. Honest about who it's not for

Trust matters more than conversion for a money product. The landing page has an explicit *"Non fa per te se…"* (not for you if…) list:

- people who need electronic invoicing (SdI);
- members of private professional pension funds;
- new artisans or traders entitled to the 50% INPS reduction;
- anyone looking for a replacement for their accountant.

The footer says plainly that it's a planning estimate, not tax advice. A free *Lite* calculator and a 14-day refund lower the risk of trying it.

| Who it's for | Pricing and FAQ |
|---|---|
| ![](media/05-fit.jpg) | ![](media/06-pricing-faq.jpg) |

## How I worked

1. **Framing:** reduced a complex tax regime to one user question and one number.
2. **Product logic:** modelled the 2026 rules (substitute tax, INPS schemes, F24 schedule, thresholds) as 9 linked sheets, with sample data so the file is useful from the first minute.
3. **Brand and landing page** in Figma: dark, high-contrast style with a single lime accent, and the threshold bar as the recurring motif.
4. **Copy:** written in plain Italian for non-experts, with guides on the topics people search for (tax calculation, F24 deadlines, INPS, the second advance, net income, the €100k limit).
5. **Launch:** one-time checkout and delivery on Payhip, with the 2027 update delivered through the same download link.

## About this case study

- Screenshots show the public landing page and sample data only. No customer data is included.
- Forfettario Tracker is a planning tool, not tax advice.

© 2026 Guido Interlandi. All rights reserved.
