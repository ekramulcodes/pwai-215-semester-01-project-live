# ক্লাস ১.৩ : CSS3 ও Tailwind CSS-এর সূচনা

| | |
|---|---|
| **You will type** | 2 `<script>` lines + a `<style>` block in `<head>`, `assets/js/tailwind-config.js` (~20 lines), classes on `index.html` |
| **Start from** | `class-02-forms-media/project` |
| **End result** | `class-03-tailwind-intro/project` |
| **Needs** | Internet connection · VS Code extensions **Live Server** + **Tailwind CSS IntelliSense** (no installation of anything else) |
| **Time plan** | 20 min CSS3 recap · 15 min setup · 60 min styling · 10 min homework |

---

## Part A – CSS3 recap in 20 min (scratch file, not saved in the project)

Make `playground.html` and show these 5 ideas with plain CSS:

```html
<style>
  .box {
    padding: 20px;            /* space inside   */
    margin: 20px;             /* space outside  */
    border: 2px solid blue;   /* the edge       */
    border-radius: 12px;      /* rounded corners (CSS3) */
    transition: transform 0.3s;   /* smooth change (CSS3) */
  }
  .box:hover { transform: scale(1.05); }       /* pseudo-class */
  @media (min-width: 768px) { .box { padding: 40px; } }  /* responsive */
</style>
<div class="box">Hover me</div>
```

> Say: "Tailwind is **not a new language**. Every Tailwind class is just one of these CSS lines with a short name.
> `p-5` = `padding: 1.25rem`, `rounded-xl` = `border-radius: 0.75rem`, `hover:scale-105` = the hover rule above."

---

## Part B – Add Tailwind to the page (15 min)

> We load Tailwind from its **CDN** (Content Delivery Network) – a link to Tailwind's file on the internet.
> **Nothing to install.** One `<script>` line and every Tailwind class works.

### Step 1 · The Tailwind script (in `<head>`, in every page)
```html
  <script src="https://cdn.tailwindcss.com"></script>
```
- `<script src="…">` = load a program from this address.
- This program reads all the class names in your HTML **while the page loads** and creates the CSS for them.

✅ **Check:** save and look at the page – it suddenly looks "plain": no big headings, no bullets, no margins.
That's Tailwind's **reset** (called *preflight*): every browser now starts from the same clean base.

Quick test – add a class and watch it work immediately:
```html
<h1 class="text-blue-600">…</h1>
```

### Step 2 · Our settings file: `public/assets/js/tailwind-config.js`
Create the folder `assets/js` and this file:

```js
// Tailwind settings: our colours, fonts and animations.
// This file must be loaded AFTER the Tailwind CDN script.
tailwind.config = {
  theme: {
    extend: {
      colors: {
        brand: {
          50: '#eef6ff',
          100: '#d9eaff',
          500: '#337dff',
          600: '#1b5ef5',
          700: '#1449e1',
          900: '#19378f',
        },
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
        display: ['Poppins', 'sans-serif'],
      },
    },
  },
};
```

| Line | Explain |
|------|---------|
| `//` lines | Comments – notes for humans. |
| `tailwind.config = {` | "Here are my settings for Tailwind." |
| `theme.extend` | **Add** to Tailwind's defaults (without `extend` you would **replace** them and lose all default colours). |
| `colors.brand` | Our own colour → we can now write `bg-brand-600`, `text-brand-500`… Change it once, the whole site changes. |
| `fontFamily.display` | Creates the class `font-display`. `sans` changes the default font to Inter. |

Then load it **right after** the CDN script:
```html
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="assets/js/tailwind-config.js"></script>
```
> Order matters: first Tailwind, then our settings. Why a separate file? All our pages use the **same** settings –
> one file means you change the brand colour in **one** place.

### Step 3 · Fonts (in `<head>`, before the scripts)
```html
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&amp;family=Poppins:wght@600;700&amp;display=swap">
```

### Step 4 · A place for our own CSS (in `<head>`, after the scripts)
```html
  <style type="text/tailwindcss">

  </style>
```
- A normal `<style>` holds CSS. `type="text/tailwindcss"` tells the Tailwind CDN: "read this too – it may use
  Tailwind features like `@apply`". We fill it in Steps 6 and 7.
- Keep the same block in **every** page (copy-paste). *(In a later semester you'll learn build tools that let
  pages share one CSS file.)*

---

## Part C – Style the page (60 min)

### Step 6 · Base styles with `@layer base` (inside the `<style type="text/tailwindcss">` block)
```css
@layer base {
  body {
    @apply font-sans text-slate-700;
  }
  h1, h2, h3 {
    @apply font-display font-semibold text-slate-900;
  }
  th, td {
    @apply py-2 pr-4 text-left;
  }
}
```
- `@layer base` = default style for plain HTML tags.
- `th, td` = every table cell gets space around it (`py-2 pr-4`) and left-aligned text – one rule for all cells
  instead of repeating classes on each `<td>`.
- `@apply` = "use these Tailwind classes inside my CSS".

### Step 7 · Our first component – a button (CSS3 + Tailwind together, same `<style>` block)
```css
@layer components {
  .btn {
    display: inline-block;
    padding: 0.75rem 1.5rem;
    border-radius: 0.75rem;
    font-weight: 600;
    transition: background-color 0.2s ease, transform 0.2s ease;
  }
  .btn-primary {
    @apply btn bg-brand-600 text-white hover:bg-brand-700;
  }
}
```
> Say: "`.btn` is **plain CSS3**. `.btn-primary` uses **@apply**. Both are valid – this is how they work together.
> Rule: make a component only for things you repeat many times (buttons, cards). Everything else: classes in HTML."

### Step 8 · Hero section – read each class aloud
```html
    <section id="hero" class="mx-auto max-w-6xl px-4 py-20">
      <h1 class="text-4xl font-bold leading-tight md:text-6xl">I build <span class="text-brand-600">fast, modern</span> websites</h1>
      <p class="mt-6 max-w-xl text-lg">Hi, I'm Ekramul – ...</p>
      <a href="contact.html" class="btn-primary mt-8">Hire me</a>
      <img src="assets/images/avatar.svg" alt="..." width="400" height="400" class="mt-10 w-64 rounded-3xl shadow-xl">
    </section>
```

| Class | CSS it makes | Meaning |
|-------|-------------|---------|
| `max-w-6xl` | `max-width: 72rem` | Content never gets wider than 1152px |
| `mx-auto` | `margin-left/right: auto` | Centre the box |
| `px-4` / `py-20` | padding left-right 1rem / top-bottom 5rem | Space inside |
| `text-4xl` | `font-size: 2.25rem` | Big text |
| `md:text-6xl` | same, but only from 768px | **Preview of responsive** (full lesson in 1.4) |
| `leading-tight` | `line-height: 1.25` | Lines closer together |
| `mt-6` | `margin-top: 1.5rem` | Space above |
| `max-w-xl` | `max-width: 36rem` | Short lines are easier to read |
| `rounded-3xl shadow-xl` | border-radius + box-shadow | CSS3 effects |

> **Number scale:** `1` = 0.25rem = 4px. So `p-4` = 16px, `mt-8` = 32px. Students only need to remember this one rule.

### Step 9 · Header, About, Projects, Footer
Type the classes for the header and the **first** project card together with students, then let them finish the
other two cards and the footer themselves (5 min). Compare with the final file.

```html
      <article class="mt-8 rounded-2xl border border-slate-200 p-6">
```
- `border border-slate-200` → 1px light-grey border. `hover:text-brand-600` on links → colour change on hover.

**The table** (from Class 1.1) – wrap it in a `<div>` so it can scroll sideways on small phones:
```html
        <div class="mt-3 overflow-x-auto">
          <table class="w-full text-sm">
            <caption class="pb-2 text-left text-slate-500">Courses and training I have completed</caption>
            <thead class="border-b-2 border-slate-300 text-slate-900">
            ...
            <tbody class="divide-y divide-slate-200">
```
- `overflow-x-auto` = if the table is wider than the screen, it scrolls inside its box (the page doesn't).
- `divide-y divide-slate-200` = a thin line **between** rows. `border-b-2` = thicker line under the header.

**The audio player:** `class="mt-2 w-full max-w-2xl"` – full width like the video.

### Step 10 · Change the brand colour live
In `tailwind-config.js`, change `600: '#1b5ef5'` to a green like `'#16a34a'` → save → the whole site changes. This is the power of a config file.

✅ **Check:** Page has fonts, colours and spacing. Header links are still stacked and project cards are full width –
**that is expected**. Layout (Flexbox/Grid) is next class.

## Common mistakes
- No styles at all → the CDN `<script>` is missing/misspelled, or you're offline (the CDN needs internet)
- Brand colours don't work → `tailwind-config.js` is loaded **before** the CDN script, or its path is wrong
- `@apply` does nothing → the `<style>` tag is missing `type="text/tailwindcss"`
- Typos like `bg-blue600` (no error, just nothing happens – IntelliSense helps)

## Homework
1. Pick your own brand colour (use https://uicolors.app to make 50–900 shades).
2. Style `contact.html`: heading sizes, spacing, `btn-primary` on the submit button.

> **Good to know (say it once):** Tailwind's website says the CDN is meant for learning and prototypes. Big companies
> add a "build step" (with Node.js) that makes the CSS file smaller and faster. Everything you learn now works
> exactly the same there – only the setup is different.
