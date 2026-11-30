# Semester 01 – Final Exam
**HTML, Tailwind CSS & AI-Powered UI/UX**

| | |
|---|---|
| **Time** | 2 hours |
| **Total marks** | 100 (Part A 20 · Part B 20 · Part C 60) |
| **Allowed** | VS Code, a browser, the Tailwind documentation (tailwindcss.com/docs). **Not allowed:** AI tools, your own project files, other people. |

Name: ______________________________  Student ID: ____________  Date: ____________

---

## Part A – Multiple choice (20 × 1 mark = 20) · ~20 minutes
Circle **one** answer.

1. Which tag should contain the **unique main content** of a page?
   a) `<section>` b) `<main>` c) `<article>` d) `<div>`

2. How many `<h1>` elements should a normal page have?
   a) 0 b) 1 c) as many as you like d) one per section

3. What does `<meta name="viewport" content="width=device-width, initial-scale=1.0">` do?
   a) Adds the page title b) Makes the page fit phone screens c) Loads Tailwind d) Improves Google ranking only

4. Which attribute describes an image for blind users and is shown if the image fails?
   a) `title` b) `src` c) `alt` d) `srcset`

5. A project card that makes sense on its own is best marked up as:
   a) `<article>` b) `<aside>` c) `<nav>` d) `<span>`

6. What happens if an `<input>` has **no `name`** attribute?
   a) The form can't be sent b) Its value is not sent c) It becomes required d) Nothing changes

7. Three radio buttons should allow only **one** choice. What must they share?
   a) the same `id` b) the same `value` c) the same `name` d) the same `class`

8. Which input type shows a **slider**?
   a) `number` b) `range` c) `slider` d) `scale`

9. What does `<datalist>` give an input?
   a) A required list b) Suggestions the user can pick or ignore c) A dropdown that only allows its options d) Validation

10. In `srcset="photo-400.jpg 400w, photo-800.jpg 800w"`, what does `800w` mean?
    a) 800 KB b) The file is 800 pixels wide c) Show it on screens wider than 800px d) 800% zoom

11. In Tailwind, `p-4` equals:
    a) 4px b) 8px c) 16px d) 40px

12. What does `md:grid-cols-3` mean?
    a) 3 columns on all screens b) 3 columns only on phones c) 3 columns from 768px and wider d) 3 medium-size columns

13. `hidden md:flex` on a menu means:
    a) Always hidden b) Hidden on phones, shown as a row from 768px c) Shown on phones, hidden on desktop d) Hidden on hover

14. Which class pair makes a parent's hover zoom its child image?
    a) `hover` + `zoom` b) `group` + `group-hover:scale-110` c) `peer` + `scale-110` d) `parent` + `child-hover`

15. Where must `tailwind-config.js` be loaded?
    a) Before the Tailwind CDN script b) After the Tailwind CDN script c) At the end of `<body>` only d) It doesn't matter

16. Which attribute lets a button open a popover **without JavaScript**?
    a) `onclick` b) `data-open` c) `popovertarget` d) `aria-controls`

17. What does `dark:bg-slate-900` do?
    a) Always a dark background b) A dark background only when the visitor's device is in dark mode c) Makes text dark d) Nothing without JavaScript

18. Which Git command uploads your commits to GitHub?
    a) `git add` b) `git commit` c) `git push` d) `git init`

19. In a cover letter / proposal, what should the **first sentence** be about?
    a) Your years of experience b) Your name c) The client's problem d) Your price

20. Why is the middle package usually highlighted as "Most popular"?
    a) It is the cheapest b) It's the package you most want to sell, and most clients pick the middle c) Fiverr requires it d) It has no revisions

---

## Part B – Short answers (5 × 4 marks = 20) · ~25 minutes
Answer in 2–5 sentences or with a short code example.

21. Explain the difference between `<section>`, `<article>` and `<div>`. Give one example of when you use each.

22. Write a `<label>` + `<input>` for a **required** Bangladeshi mobile number (11 digits, starts with `01`, then 3–9).
    Explain your `pattern`.

23. Read this class list aloud in plain words and say what it does on a phone and on a laptop:
    `mx-auto grid max-w-6xl gap-6 px-4 sm:grid-cols-2 lg:grid-cols-3`

24. You asked an AI for a section and got code with `<div>`s everywhere, `w-[400px]`, `text-[#1e3a8a]` and images without `alt`.
    Name **four** problems and how you would fix each one.

25. A client writes: "Can you also add a blog to my website for free?" The blog is not in their package.
    Write your reply (3–5 sentences) – friendly, professional, and with a next step.

---

## Part C – Practical task (60 marks) · ~75 minutes

### The task
Build a **"Meet the team"** page for a small agency called **"PixelNest"** and put it online.

Create a new folder `exam-yourname/` with `public/index.html`. Use **semantic HTML5** and **Tailwind CSS (CDN)**.
No AI tools.

The page must contain:

1. **Header** – the logo text "PixelNest" on the left, and a menu with 3 links (Team, Prices, Contact) on the right.
   On phones the menu must not overflow the screen.
2. **Team section** – heading "Meet the team" and **3 team cards** (use any placeholder image, e.g. `https://placehold.co/400x400`).
   Each card: photo (with `alt`), name, role and one sentence.
   Layout: **1 column on phones, 2 from `sm`, 3 from `lg`**. Cards lift or change shadow on hover.
3. **Prices table** – a `<table>` with a `<caption>`, a header row and 3 rows (Basic, Standard, Premium – price and delivery days).
4. **Newsletter form** – label + `type="email"` input (**required**) + submit button. The form must not send if the email is invalid.
5. **Footer** – `<footer>` with © and the year.
6. **Your own brand colour** – set in `tailwind.config` (a `brand` colour) and used at least 3 times.

### Deploy
Push the folder to a **new public GitHub repository** and deploy it on **Vercel**.

### Submit
- The GitHub repository link
- The live Vercel link

### Marking (60)
| Criteria | Marks |
|----------|------:|
| Semantic HTML (`header`, `nav`, `main`, `section`, `article`, `footer`, heading order) | 10 |
| Team cards: content, `alt` text, responsive 1 → 2 → 3 columns | 12 |
| Table: `caption`, `thead`/`tbody`, `th scope`, correct data | 8 |
| Form: label connected to input, `type="email"`, `required`, works without JS | 8 |
| Tailwind: own `brand` colour in config, consistent spacing, hover effect | 10 |
| Mobile check: no horizontal scroll at 360px, menu doesn't overflow | 6 |
| GitHub repo + live Vercel link working | 6 |
| **Total** | **60** |
