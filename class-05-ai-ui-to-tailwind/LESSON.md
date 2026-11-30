# ক্লাস ১.৫ : AI Tools দিয়ে UI/UX জেনারেট এবং Tailwind-এ রূপান্তর

| | |
|---|---|
| **You will type** | Two new sections in `index.html`: testimonials (~45 lines, by **fixing** AI code) + "How I work" (~35 lines, made with v0.dev) |
| **Start from** | `class-04-flexbox-grid/project` |
| **Also open** | `class-05-ai-ui-to-tailwind/ai-raw-output.html` (the AI's answer, with problems) |
| **End result** | `class-05-ai-ui-to-tailwind/project` |
| **Time plan** | 15 min UX basics · 10 min AI workflow · 10 min live prompting · 35 min review + refactor · 25 min v0.dev hands-on |
| **Accounts** | Free account on **v0.dev** (sign in with GitHub) and any AI chat (ChatGPT, Claude or Gemini) |

---

## Part 0 – UX basics: what makes a design "good"? (15 min)

**UI** (User Interface) = how it **looks**. **UX** (User Experience) = how easy and pleasant it is to **use**.
Before asking AI for a design, students must know how to **judge** one. Show any website and check these 6 rules:

| # | Rule | Ask yourself | In our project |
|---|------|--------------|----------------|
| 1 | **Visual hierarchy** | What do I see 1st, 2nd, 3rd? The most important thing must be the biggest/boldest. | `h1` is huge, the "Hire me" button is the only blue button in the hero |
| 2 | **Spacing (white space)** | Does content have room to breathe? Crowded = cheap. | Sections use `py-20`; one spacing scale (4, 8, 16, 24, 32px…) |
| 3 | **Colour** | 1 brand colour + greys + 1 accent. Too many colours = confusing. | `brand` blue, `slate` greys, `amber` only for stars/badges |
| 4 | **Typography** | Max 2 fonts. Headings different from body text. Lines not too long. | Poppins (headings) + Inter (text), `max-w-xl` on paragraphs |
| 5 | **Contrast & accessibility** | Can everyone read it? Light grey on white fails. | Check in DevTools → Lighthouse → Accessibility |
| 6 | **Consistency** | Do all buttons/cards look the same everywhere? | `.btn`, `.card` components |

> Quick test: **squint** at the page (or blur the screenshot). You should still see what's most important.
> Also check one thing on a phone: can you tap every button easily with your thumb?

## Part A – The workflow (10 min)

```
1. BRIEF     → write clearly what you need
2. GENERATE  → ask the AI (ChatGPT, Claude, Gemini, v0.dev …)
3. REVIEW    → find problems with a checklist
4. REFACTOR  → fix it so it matches OUR project
5. TEST      → responsive + validator
```

> Say: "AI is a fast junior developer. It writes code quickly, but **you** are the senior who reviews it.
> In the project defense you must explain every line – including the lines the AI wrote."

## Part B – Live prompting (10 min)

Write this prompt **in front of students** – explain each line of the prompt:

```
Create a testimonials section for a freelance web developer portfolio.
Use HTML5 semantic tags and Tailwind CSS v3 classes only. No JavaScript.
- Heading: "What clients say"
- 3 testimonial cards: star rating, quote, client name, client role
- Mobile-first: 1 column on phones, 3 columns from md
- Use only these colours: brand-50 to brand-900, slate, amber-400
- Accessible: correct semantic tags for quotes, screen-reader text for the stars
```

| Prompt line | Why |
|-------------|-----|
| "HTML5 semantic … Tailwind v3" | Without it, AI may give React, Bootstrap or Tailwind v4 code. |
| "No JavaScript" | We haven't learned JS. |
| Exact content list | Vague prompt = random result. |
| "Mobile-first … columns" | Otherwise AI often uses fixed widths. |
| "Only these colours" | Keeps our brand consistent. |
| "Accessible" | AI forgets this unless asked. |

Show that **a vague prompt** ("make a testimonial section") gives worse code – that's what `ai-raw-output.html` looks like.

## Part C – Review the AI code (15 min)

Open `ai-raw-output.html`. Ask students to find problems before you show the list.

| # | Problem in AI code | Why it's bad | Fix |
|---|-------------------|--------------|-----|
| 1 | `<div>` everywhere | No meaning for Google/screen readers | `<section>`, `<h2>`, `<figure>`, `<blockquote>`, `<cite>` |
| 2 | Heading is a `<div>` | Page outline is broken | `<h2>` |
| 3 | `style="padding: 80px 0;"` | Inline CSS mixed with Tailwind | `py-20` |
| 4 | `text-[#1e3a8a]` | Random colour, not our brand | `text-slate-900` / `bg-brand-900` |
| 5 | `w-[400px]` + `flex` | Breaks on phones (3×400px!) | `grid md:grid-cols-3` |
| 6 | `<img>` with no `alt`, `width`, `height` | Accessibility + layout jump | Remove photos (we don't have real ones) |
| 7 | Photos from `randomuser.me` | Fake people on a real portfolio = unethical | Names only, or real client photos with permission |
| 8 | "★★★★★" read aloud as "star star star…" | Bad for screen readers | `sr-only` text + `aria-hidden` |
| 9 | Same card classes repeated | We already have `.card` | `class="card"` |

✅ Show it at 375px wide in DevTools → horizontal scroll. Proof that AI code needs review.

## Part D – Refactor live (20 min)

Add after the projects section, before `</main>`:

```html
    <section id="testimonials" class="bg-brand-900 py-20" aria-labelledby="testimonials-title">
      <div class="mx-auto max-w-6xl px-4">
        <h2 id="testimonials-title" class="text-center text-3xl text-white">What clients say</h2>

        <div class="mt-10 grid gap-6 md:grid-cols-3">
          <figure class="card">
            <p class="text-amber-400"><span class="sr-only">Rated 5 out of 5</span><span aria-hidden="true">★★★★★</span></p>
            <blockquote class="mt-4">
              <p>"Ekramul delivered our restaurant site two days early. Mobile view is perfect!"</p>
            </blockquote>
            <figcaption class="mt-6">
              <cite class="font-semibold not-italic text-slate-900">Karim Uddin</cite>
              <span class="block text-sm text-slate-500">Owner, Spice Garden</span>
            </figcaption>
          </figure>
          <!-- copy the figure 2 more times and change the text -->
        </div>
      </div>
    </section>
```

| Code | Explain |
|------|---------|
| `aria-labelledby="testimonials-title"` | The section's name = the text of the `<h2>` with that id. |
| `<figure>` + `<blockquote>` + `<figcaption>` + `<cite>` | The correct HTML for "a quote and who said it". |
| `sr-only` | Tailwind class: hidden on screen, but screen readers read it. |
| `aria-hidden="true"` | Screen readers skip the stars. |
| `not-italic` | `<cite>` is italic by default; we remove it. |
| `block` on the role `<span>` | Puts the role on its own line. |
| `class="card"` | Reusing our component – AI didn't know it exists. |

## Part E – Hands-on with v0.dev: the "How I work" section (25 min)

**v0.dev** is an AI tool made for UI: you describe a section, it shows a **live preview**, and you can copy the code.

### Step 1 · Prompt (students type it themselves)
```
A "How I work" section for a freelance web developer portfolio.
4 numbered steps in a row: Discuss, Design, Develop, Deliver – each with a big step number,
a short title and one sentence. Plain HTML + Tailwind CSS v3 only (no React, no JavaScript).
Mobile-first: 1 column on phones, 2 from sm, 4 from lg. Use an ordered list.
```
> v0 often answers with **React** code. If it does, reply: *"Give me the same as plain HTML with Tailwind classes."*

### Step 2 · Judge the design with the 6 UX rules (Part 0)
Is the step number decorative (light colour) and the title readable? Is the spacing like the rest of our site?

### Step 3 · Review the code with the 9-point table (Part C), then refactor
Typical fixes: `<div>`s → `<ol>`/`<li>`, random colours → `brand`/`slate`, repeated card classes → `.card`.

### Step 4 · Our final version (add it after the projects section)
```html
    <section id="process" class="mx-auto max-w-6xl px-4 py-20" aria-labelledby="process-title">
      <h2 id="process-title" class="text-center text-3xl">How I work</h2>
      <p class="mt-3 text-center">A simple 4-step process from idea to live website.</p>

      <ol class="mt-10 grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
        <li class="card">
          <span class="font-display text-4xl font-bold text-brand-100" aria-hidden="true">01</span>
          <h3 class="mt-2 text-lg">Discuss</h3>
          <p class="mt-1 text-sm">We talk about your goals, pages and deadline.</p>
        </li>
        <!-- 3 more <li> for 02 Design, 03 Develop, 04 Deliver -->
      </ol>
    </section>
```

| Code | Explain |
|------|---------|
| `<ol>` | **Ordered** list – the steps happen in this order, so an `ol` is the correct tag (not `ul`, not `div`s). |
| `grid … sm:grid-cols-2 lg:grid-cols-4` | 1 → 2 → 4 columns. |
| `<li class="card">` | Each step is a list item that looks like our card. |
| `text-brand-100` + `aria-hidden` | The big number is a light decoration; screen readers already know the order from the `<ol>`. |

2–3 students share their screen: "What did v0 give you, and what did you change?"

### Screenshot → code (homework, same method)
In ChatGPT/Claude/Gemini, upload a screenshot of a section you like and prompt:
*"Convert this screenshot into semantic HTML5 + Tailwind CSS v3. Mobile-first, no JavaScript."* Then review it the same way.

## Good AI tools for UI
- **ChatGPT / Claude / Gemini** – code from a text prompt or a screenshot
- **v0.dev** – generates UI visually, then export the code
- **Figma AI / Uizard** – generate design mockups first

## Homework
1. Check your whole portfolio against the **6 UX rules** and fix at least 3 things.
2. Take a screenshot of any website section you like, ask AI to convert it to Tailwind, and write down **5 problems** you fixed.
