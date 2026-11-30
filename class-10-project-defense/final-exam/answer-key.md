# Semester 01 – Final Exam · ANSWER KEY (teacher only)

> Do **not** share this file with students. It is kept outside the `project/` folder on purpose.

## Part A – Multiple choice

| Q | Answer | Q | Answer |
|---|--------|---|--------|
| 1 | b `<main>` | 11 | c 16px |
| 2 | b 1 | 12 | c from 768px |
| 3 | b fit phone screens | 13 | b hidden on phones, row from 768px |
| 4 | c `alt` | 14 | b `group` + `group-hover:scale-110` |
| 5 | a `<article>` | 15 | b after the CDN script |
| 6 | b value not sent | 16 | c `popovertarget` |
| 7 | c same `name` | 17 | b only in dark mode |
| 8 | b `range` | 18 | c `git push` |
| 9 | b suggestions | 19 | c the client's problem |
| 10 | b 800 pixels wide | 20 | b the one you want to sell / most pick the middle |

## Part B – Model answers (4 marks each)

**21.** `<section>` = a themed block of the page with its own heading (e.g. "Services"). `<article>` = content that
makes sense on its own and could be shared alone (e.g. one project card, one blog post). `<div>` = a box with **no
meaning**, only for layout/styling (e.g. a wrapper for a grid). *Marks: 1 per correct definition (3) + 1 for good examples.*

**22.**
```html
<label for="phone">Phone *</label>
<input type="tel" id="phone" name="phone" required pattern="01[3-9][0-9]{8}" title="11 digits, e.g. 01712345678">
```
`01` = starts with 0 and 1 · `[3-9]` = one digit from 3 to 9 · `[0-9]{8}` = exactly 8 more digits → 11 digits.
*Marks: label connected with for/id (1), `type="tel"` + `required` (1), correct pattern (1), explanation (1).*

**23.** Centred box (`mx-auto`), max 1152px wide (`max-w-6xl`), 16px side padding (`px-4`), grid with 24px gaps (`gap-6`).
Phone: **1 column**. From 640px: **2 columns**. From 1024px: **3 columns**.
*Marks: centring/width/padding (1), gap (1), phone layout (1), sm + lg layouts (1).*

**24.** Any four, 1 mark each:
- `<div>`s everywhere → use semantic tags (`section`, `h2`, `article`, `figure`, `blockquote`…)
- `w-[400px]` fixed width → breaks on phones → use `w-full max-w-…` or a responsive grid
- `text-[#1e3a8a]` random colour → use the project's `brand`/`slate` colours
- `<img>` without `alt` → add a description (and `width`/`height`)
- Also accept: inline `style=""`, repeated class lists → `.card` component, missing `sr-only` text, fake stock photos.

**25.** Must include (1 mark each): friendly tone/thanks · says it's outside the current package · offers a price/time
or a package upgrade · asks a question or gives a clear next step.
*Example:* "Great idea – a blog would really help your SEO! It isn't part of the Standard package, but I can add it
for $40 and 2 extra days. Would you like me to send you an updated offer?"

## Part C – Marking guide (60)

| Criteria | Full marks when… | Common deductions |
|----------|------------------|-------------------|
| Semantic HTML (10) | `header`, `nav`, `main`, `section`, `article` per card, `footer`; one `h1`; h1 → h2 → h3 | −2 per missing landmark; −2 for skipped heading level |
| Team cards (12) | 3 cards, each with img + **meaningful** `alt`, name, role, sentence; `grid sm:grid-cols-2 lg:grid-cols-3` | −3 no responsive grid; −2 per missing alt; −2 fixed widths |
| Table (8) | `caption`, `thead`, `tbody`, `th scope="col"`, 3 correct rows | −2 per missing part |
| Form (8) | `<label for>` + matching `id`, `type="email"`, `required`, submit button; invalid email blocked | −3 no label; −3 not required |
| Tailwind (10) | `tailwind.config` with `brand` used ≥ 3×, consistent spacing scale, a hover effect | −4 no own colour; −2 no hover |
| Mobile (6) | No horizontal scroll at 360px; menu fits (wraps or `hidden md:flex` + alternative) | −3 horizontal scroll |
| Deploy (6) | Public repo + working Vercel link | −3 link broken; −3 no repo |

### Reference solution (key parts)
```html
<script src="https://cdn.tailwindcss.com"></script>
<script>
  tailwind.config = { theme: { extend: { colors: { brand: { 500: '#10b981', 600: '#059669', 700: '#047857' } } } } };
</script>
…
<header class="border-b">
  <div class="mx-auto flex max-w-6xl flex-wrap items-center justify-between gap-4 px-4 py-4">
    <a href="#" class="text-xl font-bold text-brand-600">PixelNest</a>
    <nav aria-label="Main">
      <ul class="flex gap-4">
        <li><a href="#team">Team</a></li>
        <li><a href="#prices">Prices</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </div>
</header>
<main>
  <section id="team" class="mx-auto max-w-6xl px-4 py-16">
    <h1 class="text-3xl font-bold">Meet the team</h1>
    <div class="mt-8 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
      <article class="rounded-2xl border p-6 transition hover:-translate-y-1 hover:shadow-lg">
        <img src="https://placehold.co/400x400" alt="Portrait of Sara, lead designer" width="400" height="400" class="rounded-xl">
        <h2 class="mt-4 text-xl font-semibold">Sara Ahmed</h2>
        <p class="text-brand-600">Lead designer</p>
        <p class="mt-2 text-sm">Turns ideas into clean, friendly layouts.</p>
      </article>
      <!-- 2 more -->
    </div>
  </section>
  <section id="prices" class="mx-auto max-w-6xl px-4 py-16">
    <h2 class="text-2xl font-bold">Prices</h2>
    <div class="overflow-x-auto">
      <table class="mt-4 w-full text-left">
        <caption class="text-left text-sm">Our website packages</caption>
        <thead><tr><th scope="col">Package</th><th scope="col">Price</th><th scope="col">Delivery</th></tr></thead>
        <tbody>
          <tr><td>Basic</td><td>$50</td><td>3 days</td></tr>
          <tr><td>Standard</td><td>$120</td><td>5 days</td></tr>
          <tr><td>Premium</td><td>$250</td><td>10 days</td></tr>
        </tbody>
      </table>
    </div>
  </section>
  <section id="contact" class="mx-auto max-w-6xl px-4 py-16">
    <h2 class="text-2xl font-bold">Newsletter</h2>
    <form class="mt-4 flex flex-col gap-3 sm:flex-row">
      <label for="email" class="sr-only">Email</label>
      <input type="email" id="email" name="email" required placeholder="you@example.com" class="rounded-lg border px-4 py-2">
      <button type="submit" class="rounded-lg bg-brand-600 px-5 py-2 font-semibold text-white hover:bg-brand-700">Subscribe</button>
    </form>
  </section>
</main>
<footer class="py-8 text-center text-sm">&copy; 2026 PixelNest</footer>
```
