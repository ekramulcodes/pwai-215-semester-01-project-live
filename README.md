# Semester 01 – Live Coding Course

Teach the Semester 01 project **class by class, typing the code live** in front of students.
The website grows a little in every class. By Class 1.10 it is a complete, deployed freelancer portfolio.

> **Want everything in one place?** [`FULL-PROJECT-GUIDE.md`](FULL-PROJECT-GUIDE.md) builds the complete final
> project start to finish in a single file, with every line explained.
>
> **Teaching complete beginners?** [`LESSON-LINE-BY-LINE.md`](LESSON-LINE-BY-LINE.md) explains every line of every
> file in the final project in very simple words, with line numbers and 25 practice questions.

## How to use this folder

```
semester-01-live/
├── class-00-starter/                  ← give this to students on day 1 (only images)
├── class-01-html5-semantics/
│   ├── LESSON.md                      ← your teaching script: what to type + what to say
│   └── project/                       ← the code at the END of this class
├── class-02-forms-media/
├── class-03-tailwind-intro/
├── class-04-flexbox-grid/
├── class-05-ai-ui-to-tailwind/        (+ ai-raw-output.html for the review exercise)
├── class-06-components-animations/
├── class-07-git-deploy/
├── class-08-client-communication/
├── class-09-service-packages/
└── class-10-project-defense/          ← final Semester 01 project
    └── final-exam/                    ← exam paper + answer key (teacher only)
```

**Each class starts where the previous class ended.** Class 1.4 starts from `class-03-tailwind-intro/project`
and ends at `class-04-flexbox-grid/project`.

- **Before class:** read `LESSON.md` and open the previous class's `project/` folder.
- **During class:** type each step, explain the table under it, run the ✅ check.
- **Student fell behind?** They copy the previous class's `project/` folder and continue from there.
- **After class:** share the `project/` folder of today's class as the reference solution.

## What gets built in each class

| Class | Topic | Typed live (approx.) | The site after this class |
|-------|-------|----------------------|---------------------------|
| 1.1 | HTML5 & semantic tags | ~110 lines | Home page with a learning-journey table, no design |
| 1.2 | Forms, media, validation | ~135 lines | + contact form (url, number, range, datalist…), video, audio, responsive image, map |
| 1.3 | CSS3 & Tailwind intro | config + classes | Fonts, colours, spacing, buttons |
| 1.4 | Flexbox, Grid, responsive | layout classes | Fully responsive, card grid, styled form |
| 1.5 | AI → UI/UX → Tailwind | ~80 lines | + UX basics, testimonials (fixed AI code), "How I work" (made with v0.dev) |
| 1.6 | Components & animations | ~120 lines | + mobile menu, case-study modals, dark mode, hover effects, animations |
| 1.7 | Git, GitHub, deploy | ~20 lines + terminal | **Live on Vercel**, form emails work |
| 1.8 | Client communication | Markdown docs | + freelancer profile, gig, cover letter, message templates |
| 1.9 | Service packages & offers | ~105 lines | + pricing cards, launch offer, add-ons, FAQ |
| 1.10 | Defense & final exam | polish | + SEO tags, favicon, 404 page → **final**; exam paper + answer key |

## Requirements (exactly what the Semester 01 syllabus needs – nothing more)
- **VS Code** + the **Live Server** extension
- A browser (Chrome) and an internet connection (Tailwind loads from its CDN)
- **Git** + a GitHub account (Class 1.7) · a **Vercel** account (Class 1.7, sign up with GitHub)

**No Node.js, no npm, no terminal builds.** To open any class: open its `project/` folder in VS Code →
right-click `public/index.html` → **Open with Live Server**.

*Optional:* the **Tailwind CSS IntelliSense** extension gives class-name autocomplete. It only switches on when the
folder contains a file named `tailwind.config.js` – create an **empty** one in the project folder for VS Code
(the website itself doesn't use it).

## Design choices for teaching
- **4 pages, 2 of them main pages:** most teaching happens in `index.html` and `contact.html`; `thank-you.html` and `404.html` are small message pages. Fewer pages = less copy-paste, more explaining.
- **Students write no JavaScript** in Semester 01: the mobile menu (Popover API) and FAQ (`<details>`) are pure HTML5. The only scripts are Tailwind's CDN and its settings file.
- **Tailwind via CDN** – zero installation, matches the syllabus (HTML, Tailwind CSS & AI-powered UI/UX). Build tools (Node.js/npm) are left for a later semester.
- **Demo portfolio = the instructor (Ekramul Islam)**: students replace the name, photo, bio and projects with their own as homework.
