# International Seminar on Halal Industry Collaborations, Shenzhen 2026
清真产业合作国际研讨会（深圳）2026 · Theme: Chinese Companies Going Global and Accessing Halal Markets / 中国企业出海与清真市场准入. Website (GitHub Pages), English + 中文.

## Files
- `index.html` — content: hero, Tentative Programme, Meet the Panel, Ask the Panel form, Venue & Contact
- `style.css` — design

## How to update
1. Open `index.html` and search for `[[` — these are details still to fill in.
2. Each text has two versions: `data-en` and `data-zh`. Change both.
3. Panellists (name, position, intro, expertise, **email**) are in the `PANELS` list in the `<script>` at the bottom.

## Participant questions → panel email
The "Ask the Panel" form sends each question straight to the chosen panellist's email using
[FormSubmit](https://formsubmit.co) (free, no server needed).
- The **first** question sent to each panel email triggers a one-time activation email from FormSubmit.
  The panellist (or you, with a test question) must click **Activate** once. After that, questions arrive directly.
- After activation, FormSubmit emails a random alias string. You can replace the panellist's email in `PANELS`
  with that alias so the real address is not visible in the page source.
- If sending fails, the form opens the visitor's own email app with the question ready to send.

## Publish with GitHub Pages
1. Settings → General → Danger Zone → **Change visibility → Public** (free Pages needs a public repo).
2. Settings → **Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save.
3. The site will be live in 1–2 minutes at `https://norlila01.github.io/<repo-name>/`.

## Q&A settings (live question collection)
At the top of the `<script>` in `index.html`:
```js
const QA = { open: true, closeAt: "", cc: "" };
```
- `open: false` closes the question form immediately (visitors see "提问已截止 / Questions are now closed").
- `closeAt: "2026-12-20T15:30:00+08:00"` closes it automatically at that time (open pages update within 20 seconds).
- `to:` main recipient of every question (interpreter). Questions are NOT sent to panellists directly.
- `cc:` extra recipients such as the secretariat, comma separated.

Each question is machine-translated (MyMemory, free) before sending, so the email contains the original Chinese
question plus an English translation (or the reverse for English questions). If translation fails, the question is
still sent without it.
