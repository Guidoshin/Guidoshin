# Fine Print · Reading a clinical trial with your own AI

**Independent project by Guido Interlandi: design, brand and working product.** A website that helps people read a clinical trial before they say yes. Their own AI puts the official record into plain words, and every sentence is tied to the line it comes from.

![Fine Print: a plain statement joined by a pink line to its source in the record, and the message card on a phone](media/01-cover.jpg)

**Deliverables:**

- 🌐 [Live site](https://fine-print-trials.netlify.app). Press *See an example* for the whole flow, with no AI account needed.
- 💻 [Code](https://github.com/Guidoshin/fineprint). React and TypeScript, with tests.
- 🎨 [Figma file](https://www.figma.com/design/r9cvprsRs4j7b1AxVWM39D). Landing page, key screens, design system and brand.
- 🗺️ [Discovery board](https://www.figma.com/board/s4u3sdKhq8mzSLFfkJPRd7). Problem, value, sitemap and user stories in FigJam.

---

## At a glance

| | |
|---|---|
| **Product** | Fine Print: a website that finds studies recruiting now on ClinicalTrials.gov and explains them in plain words |
| **Users** | People thinking about joining a trial, and the family members helping them |
| **My role** | Product designer. Problem framing, flows, UI, brand, design system and the coded product |
| **Scope** | A working site on desktop and phone, in six languages, with light and dark modes |
| **Tools** | Figma, FigJam, React, TypeScript, [AI Connect](https://github.com/tensorpass/aiconnect) by TensorPass, Claude, Playwright |

## The problem

A trial record is written for regulators. The person deciding whether to join reads the same page.

An AI summary is easier to read, but it creates two new problems:

1. **Blind trust.** A summary can be wrong, and the reader has no easy way to check it.
2. **Privacy.** To get a useful answer, people have to tell a website about their diagnosis, their medication and their body.

So the design had two jobs: **make every AI sentence checkable, and make every disclosure a choice.**

## Key design decisions

### 1. Two sides, joined by a line

Plain words sit on one side in large type. The official record sits on the other in small type, word for word. Press a statement and a pink line leads to the sentence it comes from.

- **The page checks the AI.** The AI must send an exact quote with every statement, and the page looks for that quote in the record. If it isn't there, the reader sees *"This line isn't in the record, so don't rely on it."*
- **On a phone** the two sides take turns, and the quote opens under the statement.

| Desktop | Results |
|---|---|
| ![](media/03-reading.jpg) | ![](media/04-results.jpg) |

### 2. Never "you're eligible"

No website can tell someone whether they qualify. So statements are sorted by what the reader can do next: *What it involves*, *Looks like a match*, *Check with the study team*, *Could rule you out* and *Missing from the record*.

The last group matters more than it sounds. In the example study, the official list of exclusions stops in the middle of a sentence. A summary would have hidden that. Fine Print points it out and suggests asking for the full list.

### 3. Bring your own AI

The answers run on the ChatGPT, Claude or Gemini account the person already has, through AI Connect. Fine Print has no server of its own, so it never sees what people type about their health.

- **Useful before connecting:** search works with no account. The invitation to connect appears once a study is open, when the reason is clear.
- **Free AI answers are switched off,** because they run on free models whose providers may train on what people type.

![Landing page](media/02-home.jpg)

### 4. Consent you can edit

Before a message to the study team is prepared, each personal detail gets its own line. Strike one out and it goes under a bar of ink. Any question that mentions it goes too.

That second part came from reviewing the first version: striking out *Medication* still left the medicine's name inside a question.

The message then opens in the person's own email. Nothing is sent from the site.

![Message to the study team, with two details struck out](media/05-message.jpg)

### 5. Only studies that are open where you are

A study can be recruiting in one country while its site in yours is still closed. For type 2 diabetes in Italy on 22 December 2026, a simple search listed 40 studies. Only 34 had a site recruiting there, so those are the ones Fine Print shows.

Cities had a second problem. Study teams type their own, so the registry holds both Rome and Roma. Breast cancer in Rome found 27 studies on 23 December 2026. Asking for both names finds 65.

### 6. A map for people choosing where

The map counts the studies recruiting in each country and city, with their stage and who can join.

- **Circles, not coloured countries:** a circle's area is the count, so a large country doesn't look busier than it is. The bars beside the globe hold the same numbers.
- **The same pink line** ties a country's name to its place on the globe.

![The map in Italian, with Italy chosen and its studies on breast cancer by city](media/09-map.jpg)

### 7. Published papers, only when asked

Under each record, a button looks for papers on PubMed and says what it sends. Reviews appear only for a medicine named in the paper's title, because looser searches brought papers that had nothing to do with the study.

### 8. Six languages, mirrored where it matters

English, Italian, French, Hebrew, Arabic and Chinese. An Italian visitor can type *Tumore al seno* and *Roma*, and the site asks the English registry with the right words. In Hebrew and Arabic the whole layout mirrors, including the line between the two sides. The record stays in English, because it is the source.

| Phone | Arabic, in dark mode |
|---|---|
| ![](media/06-phones.jpg) | ![](media/07-arabic.jpg) |

## Brand

**A careful friend who has read the whole leaflet.** Exact, calm and on your side.

The look comes from a medicine leaflet: one ink, thin paper, tiny type and a highlighter. The F in the logo is a page, with a solid stem for the plain words, lines of fine print and one stroke of the marker. Pink is kept for the source line and the few things that point to it.

![Fine Print logo and how it is built](media/08-brand.jpg)

## How I worked

1. **Framing** in FigJam: problem, value, assumptions to test, sitemap and user stories.
2. **Reference research** on award-winning sites, for the idea of a page split by a seam.
3. **Design and code together.** I worked with Claude on both, and directed and reviewed the work on the running site, not on static pictures.
4. **Checked against the source.** I compared the site's search with the registry through a ClinicalTrials.gov MCP connector, which is how the 40 against 34 difference came up.
5. **Tested the flows:** 23 unit tests and 9 browser tests, covering the quote check, the strike-outs, the map and all six languages.
6. **Design system in Figma:** colour, type and components, linked to the landing page and the key screens.

## What I would test next

- Do people press a statement to check it, or trust it because they could?
- Does *Looks like a match* read as *you qualify*? If so, the words change.
- Is the bar of ink clear without the help text?

## About this case study

- The study in the screenshots is a real public record, NCT06641466, saved on 22 December 2026. The person and the AI's answers are made up.
- Fine Print has not been tested with patients yet. The Italian, French, Hebrew, Arabic and Chinese texts were drafted with AI and need a native review.
- It explains public records. It isn't medical advice, and it isn't affiliated with ClinicalTrials.gov, PubMed or the U.S. National Library of Medicine.

© 2026 Guido Interlandi. The code is open source under Apache 2.0.
