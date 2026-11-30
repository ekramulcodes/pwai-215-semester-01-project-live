# ক্লাস ১.৬ : Tailwind Advanced Components & Animations

| | |
|---|---|
| **You will type** | Mobile menu (~20 lines), case-study modal (~25 lines per project), dark mode (`dark:` classes), 2 custom animations (~15 lines), hover effects, form error style |
| **Start from** | `class-05-ai-ui-to-tailwind/project` |
| **End result** | `class-06-components-animations/project` |
| **Time plan** | 5 min recap · 95 min live coding (6 mini-projects) · 5 min Q&A |

> Today we make the site feel "alive" – and we still write **zero JavaScript**.

---

## Mini-project 1 · Sticky glass header (5 min)

```html
  <header class="sticky top-0 z-40 border-b border-slate-200 bg-white/80 backdrop-blur">
```

| Class | Explain |
|-------|---------|
| `sticky top-0` | Header scrolls normally, then **sticks** to the top. |
| `z-40` | Stays **above** other content (higher z = closer to you). |
| `bg-white/80` | White with 80% opacity (the `/80`). |
| `backdrop-blur` | Blurs what's behind it → "glass" effect (CSS3 `backdrop-filter`). |

## Mini-project 2 · Mobile menu with the Popover API (20 min)

**Problem:** on phones, the menu is too wide. **Plan:** hide it on phones, show a ☰ button that opens a side panel.

### 2a. Hide the desktop menu on phones
```html
        <ul class="hidden gap-6 md:flex">
```
- `hidden` = `display: none` on phones. `md:flex` = show as flex from 768px.

### 2b. The ☰ button (after `</nav>`, inside the header's `<div>`)
```html
      <button type="button" popovertarget="mobile-menu" class="rounded-lg p-2 hover:bg-slate-100 md:hidden">
        <span class="sr-only">Open menu</span>
        <svg class="h-6 w-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M4 6h16M4 12h16M4 18h16"/></svg>
      </button>
```

| Code | Explain |
|------|---------|
| `popovertarget="mobile-menu"` | **HTML5 magic:** clicking this button opens/closes the element with `id="mobile-menu"`. No JavaScript! |
| `md:hidden` | Opposite of the menu: visible on phones, hidden from 768px. |
| `sr-only` text | The button has only an icon, so we give screen readers a text. |
| `<svg>` with `<path d="M4 6h16…">` | Three lines = ☰ icon. `M` = move to, `h16` = draw 16 to the right. `stroke="currentColor"` = same colour as the text. |

### 2c. The panel (after the `</div>`, still inside `<header>`)
```html
    <nav id="mobile-menu" popover aria-label="Mobile" class="m-0 ml-auto h-dvh w-64 bg-white p-6 shadow-2xl backdrop:bg-slate-900/50">
      <button type="button" popovertarget="mobile-menu" popovertargetaction="hide" class="mb-6 font-semibold">✕ Close</button>
      <ul class="space-y-4 text-lg">
        <li><a href="#about" class="hover:text-brand-600">About</a></li>
        <li><a href="#projects" class="hover:text-brand-600">Projects</a></li>
        <li><a href="contact.html" class="hover:text-brand-600">Contact</a></li>
      </ul>
    </nav>
```

| Code | Explain |
|------|---------|
| `popover` | Hidden by default; shown on top of everything when its button is clicked. Also closes with **Esc** or clicking outside – free accessibility! |
| `m-0 ml-auto` | Browsers centre popovers; this pushes it to the **right edge**. |
| `h-dvh` | Full screen height (dynamic viewport height – works with mobile browser bars). |
| `backdrop:bg-slate-900/50` | `backdrop:` styles the dark layer behind the popover. |
| `popovertargetaction="hide"` | This button only **closes**. |
| `space-y-4` | Vertical space between list items. |

✅ **Check:** DevTools → 375px → click ☰ → panel slides in. Click outside or press Esc → closes.

> Copy the same code (and the updated `<style>` block) into `contact.html` (links become `index.html#about`, `index.html#projects`).

## Mini-project 3 · Hover effects with `group` (15 min)

### 3a. Button lift + press (in the `<style type="text/tailwindcss">` block)
```css
  .btn-primary {
    @apply btn bg-brand-600 text-white hover:-translate-y-0.5 hover:bg-brand-700 active:scale-95;
  }
```
- `hover:-translate-y-0.5` = move up 2px on hover. `active:scale-95` = shrink a little while clicking (feels like a real button).
- The smooth motion comes from `transition` we wrote in `.btn` in Class 1.3.

### 3b. Card lift
```css
  .card {
    @apply rounded-2xl border border-slate-200 bg-white p-6 transition duration-300 hover:-translate-y-1 hover:shadow-xl;
  }
```

### 3c. Zoom the image when hovering the **card** – the `group` trick
```html
        <article class="card group flex flex-col">
          <figure class="overflow-hidden rounded-xl">
            <img ... class="transition duration-500 group-hover:scale-110">
```

| Class | Explain |
|-------|---------|
| `group` on the parent | Marks the card as a "group". |
| `group-hover:scale-110` on the child | "When the **parent** is hovered, zoom **me** 110%". Normal `hover:` would only work when hovering the image itself. |
| `overflow-hidden` on the figure | Cuts off the zoomed part so the image stays inside its rounded box. |

## Mini-project 4 · Custom animations (15 min)

Tailwind has `animate-spin`, `animate-pulse`, `animate-bounce`. We'll create **our own** in `assets/js/tailwind-config.js` → inside `extend`:

```js
      keyframes: {
        'fade-up': {
          '0%': { opacity: '0', transform: 'translateY(24px)' },
          '100%': { opacity: '1', transform: 'translateY(0)' },
        },
        float: {
          '0%, 100%': { transform: 'translateY(0)' },
          '50%': { transform: 'translateY(-12px)' },
        },
      },
      animation: {
        'fade-up': 'fade-up 0.8s ease-out both',
        float: 'float 5s ease-in-out infinite',
      },
```

| Part | Explain |
|------|---------|
| `keyframes` | The **steps** of the movement (CSS3 `@keyframes`). `0%` = start, `100%` = end. |
| `fade-up` | Starts invisible and 24px lower → ends visible in place. |
| `float` | Up and down forever. |
| `animation` | Creates the class `animate-fade-up` = name + duration + easing + repeat. |
| `both` | Keep the start style before and the end style after. |
| `infinite` | Repeat forever. |

Use them in the hero:
```html
      <div class="animate-fade-up">           <!-- text -->
      <img ... class="... animate-float ...">  <!-- photo -->
```

### Accessibility: respect "reduce motion" (bottom of the `<style>` block)
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation: none !important;
    transition: none !important;
  }
}
```
> Some people get dizzy from animations and turn them off in their phone/OS settings. This rule respects that.

## Mini-project 5 · Modal (popup) dialog: project case studies (15 min)

Same Popover API as the mobile menu – but this time it opens **in the centre** like a classic modal.
In each project card, replace the "Live demo" link with:

```html
          <div class="mt-4 flex gap-6">
            <a href="https://example.com" class="font-semibold text-brand-600 hover:underline">Live demo</a>
            <button type="button" popovertarget="case-spice" class="font-semibold text-slate-600 hover:underline">Case study</button>
          </div>

          <div id="case-spice" popover class="w-11/12 max-w-lg rounded-2xl bg-white p-8 text-slate-700 shadow-2xl backdrop:bg-slate-900/50">
            <h3 class="text-xl">Spice Garden – case study</h3>
            <dl class="mt-4 space-y-3 text-sm">
              <div>
                <dt class="font-semibold text-slate-900">Problem</dt>
                <dd>The restaurant took all orders by phone and had no website.</dd>
              </div>
              <!-- 2 more <div>s: Solution and Result -->
            </dl>
            <button type="button" popovertarget="case-spice" popovertargetaction="hide" class="btn-primary mt-6">Close</button>
          </div>
```

| Code | Explain |
|------|---------|
| `<div class="flex gap-6">` | Puts the link and the button side by side. |
| `<button popovertarget="case-spice">` | Opens the popover with `id="case-spice"`. **Each project needs its own id** (`case-brightpath`, `case-shopeasy`). |
| `popover` (no `m-0 ml-auto`) | Without our position classes, the browser **centres** the popover → a modal. |
| `w-11/12 max-w-lg` | 11/12 of the screen width on phones, but never wider than 32rem on big screens. |
| `text-slate-700` | Popovers don't inherit the page's text colour, so we set it. |
| `<dl>` / `<dt>` / `<dd>` | A **description list**: terms (`dt`) and their descriptions (`dd`) – perfect for "Problem: …". |
| Close button | `popovertargetaction="hide"`. **Esc** and clicking outside also close it. |

> Why a case study? Clients don't buy "a website" – they buy a **result**. Problem → Solution → Result shows that.

## Mini-project 6 · Dark mode (20 min)

Tailwind has a `dark:` prefix: `dark:bg-slate-900` = "use this **only when the visitor's phone/computer is in dark mode**".
No setting and no JavaScript needed – Tailwind follows the operating system automatically.

### 6a. Base colours (in the `<style>` block)
```css
    @layer base {
      html {
        color-scheme: light dark;
      }
      body {
        @apply bg-white font-sans text-slate-700 dark:bg-slate-950 dark:text-slate-300;
      }
      h1, h2, h3 {
        @apply font-display font-semibold text-slate-900 dark:text-white;
      }
```
- `color-scheme: light dark` (CSS3) = form controls, scrollbars and date pickers also turn dark.
- Body: white → almost black (`slate-950`). Text: dark grey → light grey. Headings → white.

### 6b. Components
```css
      .card {
        @apply … dark:border-slate-800 dark:bg-slate-900;
      }
      .form-input {
        @apply … dark:border-slate-700 dark:bg-slate-800 dark:text-white;
      }
```

### 6c. The pattern for every class in the HTML
Go through the page and give each light colour a dark partner:

| Light | Dark partner | Example |
|-------|--------------|---------|
| `bg-white` | `dark:bg-slate-900` | mobile menu, modals |
| `bg-slate-50` | `dark:bg-slate-900` | About and FAQ sections |
| `text-slate-900` | `dark:text-white` | logo, prices, names |
| `text-slate-600` / `500` | `dark:text-slate-300` / `400` | menu links, captions |
| `border-slate-200` / `300` | `dark:border-slate-800` / `700` | header line, table lines |
| `text-brand-600` | `dark:text-brand-500` | links (a bit lighter = easier to read on dark) |

```html
  <header class="sticky top-0 z-40 border-b border-slate-200 dark:border-slate-800 bg-white/80 dark:bg-slate-950/80 backdrop-blur">
```

✅ **Test it:** DevTools → **⋮ → More tools → Rendering → Emulate CSS media feature prefers-color-scheme: dark**.
Or switch your phone/computer to dark mode.

> Tip: write the `dark:` class **right after** its light partner – then you can see the pairs at a glance.

## Bonus (if time) · Friendly form errors (5 min)
```css
  .form-input:user-invalid {
    @apply border-red-500;
  }
```
- `:user-invalid` = invalid **after the user has typed/left the field**. (`:invalid` would make the form red before the user even starts.)

## Common mistakes
- Forgot `group` on the parent → `group-hover:` does nothing
- `popovertarget` and `id` spelled differently → button does nothing
- Changed `tailwind-config.js` or the `<style>` block but nothing happens → hard-refresh the browser (Ctrl + Shift + R)
- Too many animations → looks cheap. Rule: 1–2 animations per page.
- Two modals open the same one → the `popovertarget` values were copy-pasted without changing the id
- Something is unreadable in dark mode → a light colour class has no `dark:` partner

## Homework
1. Make a "Back to top" link (`href="#hero"`) fixed at the bottom-right (`fixed bottom-6 right-6`) with a hover animation.
2. Create your own keyframe animation (e.g. `wiggle`) and use it on the "Hire me" button on hover only (`hover:animate-wiggle`).
