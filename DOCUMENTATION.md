# Crystal Epil Studio – Virtual Assistant Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Quick Start](#quick-start)
3. [HTML Structure](#html-structure)
4. [JavaScript API Reference](#javascript-api-reference)
   * [`showAnswer(questionKey)`](#showanswerquestionkey)
   * [`showPrices()`](#showprices)
   * [`goBack()`](#goback)
5. [Data Structures](#data-structures)
6. [Styling & Themes](#styling--themes)
7. [Extending the Assistant](#extending-the-assistant)
8. [License](#license)

---

## Project Overview
This repository contains a single-page, static web application that serves as a **virtual assistant** for the *Crystal Epil Studio*. The page provides:

* A menu with frequently-asked questions (FAQ) about electroepilation.
* Price lists for services offered.
* Contextual answers rendered dynamically when users click menu items.

The entire logic lives in one HTML file (`index.html`) with embedded CSS & JavaScript. No external build tool or framework is required.

---

## Quick Start
1. **Clone** or **download** this repository.
2. Open `index.html` directly in any modern browser.
3. Click on the buttons to interact with the assistant.

> **Tip:** Host the file on any static hosting service (e.g., GitHub Pages, Netlify, Vercel) for a public demo—no backend needed.

---

## HTML Structure
The high-level layout is:

```html
<div class="container">
  <div class="header"> … </div>
  <div class="menu" id="mainMenu"> … </div>
  <div class="chat-container" id="chatContainer"> … </div>
  <div class="address-section"> … </div>
</div>
```

Key elements / IDs you may hook into:
* **`mainMenu`** – holds the grid of question buttons.
* **`chatContainer`** – holds the dynamic answer panel; hidden until a question is selected.
* **`answerContent`** – `<div>` where answer HTML is injected.

---

## JavaScript API Reference
The public API consists of *three* functions plus an `answers` map defined in the `<script>` tag near the bottom of `index.html`.

### `showAnswer(questionKey)`
Displays the answer for a given FAQ entry.

| Parameter | Type | Description |
|-----------|------|-------------|
| `questionKey` | `string` | Key into the [`answers`](#data-structures) object (e.g. `'what-is'`). |

**Behavior**
1. Hides the main menu (`mainMenu`).
2. Shows `chatContainer`.
3. Builds rich HTML (title + content) and injects it into `answerContent`.

```js
// Example: Show “Ce este electroepilarea?”
showAnswer('what-is');
```

### `showPrices()`
Renders the price list panel.

*No parameters.*

```js
// Example: Display price list
showPrices();
```

### `goBack()`
Returns the UI to the main menu.

*No parameters.*

```js
// Example: Navigate back to questions
// Typically triggered by the ← Înapoi button, but may be called programmatically
goBack();
```

---

## Data Structures
The **`answers`** constant is an object whose keys correspond to FAQ identifiers and whose values are objects with two fields:

```ts
interface AnswerEntry {
  title: string;   // Title shown as <h4>
  content: string; // HTML markup injected into answerContent
}
```

Example excerpt:

```js
const answers = {
  'what-is': {
    title: 'Ce este electroepilarea?',
    content: `…`
  },
  // … more entries …
};
```

Adding a new FAQ is as simple as appending another property to this object *and* creating a matching `question-btn` in the menu grid.

---

## Styling & Themes
All CSS is declared in a `<style>` block at the top of `index.html`. Notable classes / sections:

| Selector | Purpose |
|----------|---------|
| `.container` | Main wrapper with rounded corners / shadow |
| `.header`, `.address-section` | Decorative gradient bands |
| `.question-grid`, `.question-btn` | Responsive FAQ menu |
| `.chat-container`, `.answer` | Scrollable answer panel |

Feel free to extract styles into a separate `.css` file if the project grows.

---

## Extending the Assistant
1. **Add new FAQ** – Append to the `answers` object and add a new button.
2. **Change language** – Replace Romanian text in titles, content, and buttons.
3. **Integrate analytics** – Hook into the public API functions to record events.
4. **Framework migration** – If you later adopt a framework (React/Vue/etc.), these functions can map to component event handlers.

---

## License
This project is released under the **MIT License**. Feel free to adapt it to your needs.