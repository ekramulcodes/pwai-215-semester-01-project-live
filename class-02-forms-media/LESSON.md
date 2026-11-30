# ক্লাস ১.২ : মোডার্ন ফরম, মিডিয়া এবং HTML5 ভ্যালিডেশন

| | |
|---|---|
| **You will type** | `contact.html` (new, ~115 lines – header/footer are copy-paste), `thank-you.html` (15 lines), video + audio + responsive image in `index.html` (~20 lines) |
| **Start from** | `class-01-html5-semantics/project` |
| **End result** | `class-02-forms-media/project` |
| **Time plan** | 5 min recap · 85 min live coding · 10 min validation · 5 min homework |

---

## Step 1 · Create `contact.html` (5 min)
Copy `index.html` → rename to `contact.html`. Delete everything **inside** `<main>`.
Change the `<title>` and `description`. Change the menu links to `index.html#about` and `index.html#projects`.

> Say: "`#about` alone only works on the same page. From another page we write `index.html#about`."

## Step 2 · The `<form>` tag (5 min)

```html
    <section id="contact">
      <h1>Let's work together</h1>
      <p>Fill in the form and I will reply within 24 hours.</p>

      <form action="thank-you.html" method="POST">

      </form>
    </section>
```

| Attribute | Explain |
|-----------|---------|
| `action` | **Where** the data goes when the user clicks Send. For now, a thank-you page. In Class 1.7 we send it to Web3Forms, which emails it to us. |
| `method="POST"` | Send the data hidden in the request body. `GET` would put it in the URL – bad for personal data. |

## Step 3 · Text fields + validation (15 min)

```html
        <fieldset>
          <legend>About you</legend>

          <label for="name">Full name *</label>
          <input type="text" id="name" name="name" required minlength="3" placeholder="e.g. Karim Uddin">

          <label for="email">Email *</label>
          <input type="email" id="email" name="email" required placeholder="you@company.com">

          <label for="phone">Phone</label>
          <input type="tel" id="phone" name="phone" pattern="01[3-9][0-9]{8}" placeholder="01XXXXXXXXX"
                 title="11-digit Bangladeshi number, e.g. 01712345678">
        </fieldset>
```

| Code | Explain |
|------|---------|
| `<fieldset>` + `<legend>` | Groups related fields with a title. Long forms feel shorter. |
| `<label for="name">` + `id="name"` | Connects the label to the input. Click the label → cursor jumps into the box. **Demo this!** |
| `name="name"` | The key the server receives (`name=Karim`). No `name` = the value is **not sent**. |
| `type="email"` | Browser checks for `@` and a domain. On phones it shows the `@` keyboard. |
| `type="tel"` | Opens the number keypad on phones. |
| `required` | Can't submit if empty. |
| `minlength="3"` | At least 3 characters. |
| `placeholder` | Grey hint text. It is **not** a label replacement. |
| `pattern="01[3-9][0-9]{8}"` | A rule (regex): starts with `01`, then a digit 3–9, then exactly 8 digits = 11 digits total. |
| `title` | Shown in the error bubble when the pattern fails. |

✅ **Check:** Click "Send" with empty fields → the browser stops you. Type `abc` in email → error. Type `0123` in phone → error. **No JavaScript was needed!**

> Add the `<button type="submit">Send request</button>` now (before `</form>`) so you can test.

## Step 4 · Select, radio, date, textarea (15 min)

```html
        <fieldset>
          <legend>Your project</legend>

          <label for="service">Service *</label>
          <select id="service" name="service" required>
            <option value="">-- Choose a service --</option>
            <option value="landing">Landing page</option>
            <option value="business">Business website</option>
            <option value="convert">Design to code</option>
          </select>

          <p>Package *</p>
          <label><input type="radio" name="package" value="basic" required> Basic</label>
          <label><input type="radio" name="package" value="standard"> Standard</label>
          <label><input type="radio" name="package" value="premium"> Premium</label>

          <label for="deadline">Deadline</label>
          <input type="date" id="deadline" name="deadline">

          <label for="message">Project details *</label>
          <textarea id="message" name="message" rows="5" required minlength="20"></textarea>
        </fieldset>
```

| Code | Explain |
|------|---------|
| `<option value="">` | Empty first option + `required` = user **must** pick something real. |
| `type="radio"` with the **same `name`** | Only one can be selected. Different names = not a group (demo the bug!). |
| `<label><input> Basic</label>` | Wrapping the input inside the label also connects them – no `for`/`id` needed. |
| `type="date"` | Free calendar picker. |
| `<textarea rows="5">` | Multi-line text. It has a closing tag, unlike `<input>`. |

## Step 4b · More modern input types (15 min)

**In "About you"** (after the phone field):
```html
          <label for="website">Current website</label>
          <input type="url" id="website" name="website" placeholder="https://...">
```
**In "Your project"** (after the deadline field):
```html
          <label for="industry">Industry</label>
          <input type="text" id="industry" name="industry" list="industries" placeholder="Start typing...">
          <datalist id="industries">
            <option value="Restaurant"></option>
            <option value="Education"></option>
            <option value="E-commerce"></option>
            <option value="Real estate"></option>
          </datalist>

          <label for="budget">Budget (USD)</label>
          <input type="number" id="budget" name="budget" min="50" max="5000" step="10" placeholder="e.g. 120">

          <label for="urgency">How urgent is it? (1 = flexible, 5 = very urgent)</label>
          <input type="range" id="urgency" name="urgency" min="1" max="5" value="3">
```

| Code | Explain |
|------|---------|
| `type="url"` | Must be a full web address starting with `http://` or `https://`. Phones show a keyboard with `.com` and `/`. |
| `list="industries"` + `<datalist id="industries">` | **Suggestions** while typing – the user can pick one **or type something else**. (A `<select>` only allows its options.) |
| `type="number"` | Only numbers. Phones show the number keypad; desktop shows ▲▼ arrows. |
| `min` / `max` / `step` | Smallest allowed, biggest allowed, and the "jump" size (10 → 50, 60, 70…). The browser blocks other values. |
| `type="range"` | A **slider**. Good when the exact number doesn't matter much. `value="3"` = start in the middle. |

✅ **Check:** type `abc` in the website field → error on Send. Type `30` as budget → "must be 50 or more".

### Demo only: file upload (show it, but don't add it to the form)
```html
<input type="file" name="files" accept="image/*,.pdf" multiple>
```
- `type="file"` opens the "choose file" window. `accept` limits the file types; `multiple` allows several files.
- A form that sends files also needs `enctype="multipart/form-data"` on the `<form>` tag.
- **Why it's not in our project:** the free Web3Forms plan (Class 1.7) doesn't accept file attachments. Clients can paste a
  Google Drive link in the message instead.

## Step 5 · Checkbox + submit (5 min)

```html
        <label><input type="checkbox" name="consent" required> I agree to be contacted *</label>

        <button type="submit">Send request</button>
```

- A `required` checkbox must be ticked.
- `<button type="submit">` sends the form. (`type="reset"` would clear it.)

Then create `thank-you.html` (simple page: `<h1>Thank you!</h1>` + link home) and submit a valid form.

## Step 6 · Media: video with captions (10 min) – in `index.html` → About section

```html
      <h3>Say hello</h3>
      <video controls width="640" height="360" poster="assets/images/video-poster.svg">
        <source src="assets/media/intro.mp4" type="video/mp4">
        <track kind="captions" src="assets/media/intro-captions.vtt" srclang="en" label="English">
        Your browser does not support video.
      </video>
```

| Code | Explain |
|------|---------|
| `controls` | Shows play/pause/volume. Without it there are no buttons. |
| `poster` | Image shown before the video plays. |
| `<source type>` | You can add several formats; the browser plays the first it supports. |
| `<track kind="captions">` | Subtitles from a `.vtt` file – for deaf users and people watching without sound. Open the `.vtt` file and show its simple format. |
| Text inside | Fallback for very old browsers. |

> Students record their own 15-second intro on a phone and save it as `assets/media/intro.mp4`. Also mention `<audio controls>` works the same way.

## Step 6b · Audio (5 min) – right after the video

```html
      <p>Prefer to listen? Here is the audio version:</p>
      <audio controls>
        <source src="assets/media/intro.mp3" type="audio/mpeg">
        Your browser does not support audio.
      </audio>
```
- Works exactly like `<video>`: `controls` shows the player, `<source>` gives the file and its type (`audio/mpeg` = MP3).
- Record it on your phone (voice memo) and save it as `assets/media/intro.mp3`.

## Step 6c · Responsive images with `srcset` (10 min) – change the hero `<img>`

```html
      <img src="assets/images/avatar-400.png"
           srcset="assets/images/avatar-400.png 400w, assets/images/avatar-800.png 800w"
           sizes="400px"
           alt="Portrait of Ekramul Islam" width="400" height="400">
```

| Attribute | Explain |
|-----------|---------|
| `src` | The normal image – used by old browsers. |
| `srcset` | A **list of the same photo in different sizes**. `400w` = "this file is 400 pixels wide". |
| `sizes="400px"` | "On the page, this image is shown 400px wide." |
| Result | A normal screen downloads the **400px** file. A sharp phone screen (2× pixels, "Retina") downloads the **800px** file so the photo isn't blurry. Small screens never download a huge file → faster. |

> Make the two sizes from your real photo with any image editor (or squoosh.app): 400×400 and 800×800 pixels.
> Tip: one tag can be split over several lines – the browser doesn't care, and it's easier to read.

## Step 7 · Embed a map with `<iframe>` (5 min) – in `contact.html`

```html
    <section id="location">
      <h2>Where I work</h2>
      <iframe title="Map of Dhaka" src="https://www.openstreetmap.org/export/embed.html?bbox=90.35%2C23.70%2C90.45%2C23.82&amp;layer=mapnik"
              width="600" height="300" loading="lazy"></iframe>
    </section>
```

- `<iframe>` = a window showing another website (maps, YouTube).
- `title` is required for accessibility. `loading="lazy"` loads it only when the user scrolls near it → faster page.
- For Google Maps: Share → Embed a map → copy the `src`.

## Step 8 · HTML validation (15 min)
1. Go to https://validator.w3.org/#validate_by_input, paste `contact.html` → fix all errors.
2. Break something on purpose (remove a `</label>`, duplicate an `id`) → show the error messages.

## Common mistakes
- `for` and `id` don't match → clicking the label does nothing
- Radio buttons with different `name` values → all can be selected
- Forgetting `name` → field is not sent
- Using `placeholder` instead of a `<label>`

## Homework
1. Add a "How did you find me?" `<select>` and a "Budget" `<input type="number" min="50">`.
2. Record your intro video and add it.
3. 0 errors in the validator for all three pages (`index.html`, `contact.html`, `thank-you.html`).
