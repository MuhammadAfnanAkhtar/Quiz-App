<div align="center">

<img width="6000" height="2067" alt="Quiz" src="https://github.com/user-attachments/assets/671f1f8e-826d-4e1d-935b-c520b1a12924" />


# ⚡ Quiz App

### *Test your knowledge. Beat the clock. Prove yourself.*

<br/>

[![HTML5](https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-%23F7DF1E.svg?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Google Fonts](https://img.shields.io/badge/Google_Fonts-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://fonts.google.com/)


<br/>

> A fast, minimal, and fully client-side quiz experience —  
> no frameworks, no build steps, just pure web.

<br/>

[🎮 Get Started](#-getting-started) · [✨ Features](#-features) · [🛠️ Customize](#️-customization) · [🤝 Contribute](#-contributing)

</div>

---

<br/>

## ✨ Features

<br/>

<table>
<tr>
<td width="50%">

**🎯 Smart Quiz Engine**
- 4 hand-picked categories
- 5 to 25 configurable questions
- No repeated questions per session

</td>
<td width="50%">

**⏱️ Race Against the Clock**
- 15-second countdown per question
- Auto-advances on timeout
- Correct answer revealed on expiry

</td>
</tr>
<tr>
<td width="50%">

**🎨 Instant Visual Feedback**
- ✅ Correct answers glow **green**
- ❌ Wrong answers highlight **red**
- Smooth, satisfying transitions

</td>
<td width="50%">

**📊 Score & Replay**
- Full score summary at the end
- One-click **Try Again** to restart
- Zero page reloads — fully stateful

</td>
</tr>
</table>

<br/>

---

## 🗂️ Project Structure

```
📦 Quiz App
 ┣ 📄 Index.html          ← Setup, quiz & result screen markup
 ┣ 🎨 style.css           ← All styles and answer state visuals
 ┣ 🖼️ confetty.png        ← Celebration image on result screen
 ┗ 📁 Javascript/
    ┣ 📝 question.js      ← Question bank, grouped by category
    ┗ ⚙️ script.js        ← Core logic: timer, scoring, navigation
```

<br/>

---

## 🚀 Getting Started

### 1 · Clone the Repository

```bash
git clone https://github.com/MuhammadAfnanAkhtar/quiz-app.git
cd quiz-app
```

### 2 · Run Locally

Simply double-click `Index.html` — it opens straight in your browser. No installs, no setup, no waiting.

<br/>

---

## 🎮 How It Works

```
┌─────────────────────────────────────────────────┐
│                                                  │
│  1. SETUP      Pick a category + question count  │
│       ↓                                          │
│  2. QUESTION   15s timer starts immediately      │
│       ↓                                          │
│  3. ANSWER     Click to lock in → feedback shown │
│       ↓                                          │
│  4. NEXT       Advance to the next question      │
│       ↓                                          │
│  5. RESULTS    Score summary + Try Again button  │
│                                                  │
└─────────────────────────────────────────────────┘
```

<br/>

---

## 🛠️ Customization

### ➕ Add or Edit Questions

Open `Javascript/question.js` — each category follows this schema:

```javascript
{
  category: "programming",   // matches the setup screen option
  questions: [
    {
      question: "What does CSS stand for?",
      options: [
        "Computer Style Sheets",
        "Cascading Style Sheets",   // ← correct
        "Creative Style System",
        "Colorful Style Syntax"
      ],
      correctAnswer: "Cascading Style Sheets"
    }
  ]
}
```

### ⏱️ Change the Timer

Open `Javascript/script.js` and update:

```javascript
const QUIZ_TIME_LIMIT = 15; // change to any value in seconds
```

<br/>

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 (custom properties, animations) |
| Logic | Vanilla JavaScript (ES6+) |
| Fonts | Google Fonts — Montserrat |
| Icons | Google Material Symbols |
| Build | None — zero dependencies |

<br/>

---

## 🤝 Contributing

All contributions are warmly welcome!

```bash
# 1. Fork the repo on GitHub

# 2. Clone your fork
git clone https://github.com/your-username/quiz-app.git

# 3. Create a feature branch
git checkout -b feature/amazing-feature

# 4. Commit your changes
git commit -m "feat: add amazing feature"

# 5. Push and open a PR
git push origin feature/amazing-feature
```

> 💡 Please keep PRs focused and include a short description of what changed and why.

<br/>


---

<div align="center">

**Built with 🤍 by [Muhammad Afnan Akhtar](https://github.com/MuhammadAfnanAkhtar)**

*No frameworks. No build tools. Just the web, the way it was meant to be.*

<br/>

[![Follow on GitHub](https://img.shields.io/github/followers/MuhammadAfnanAkhtar?label=Follow&style=social)](https://github.com/MuhammadAfnanAkhtar)

</div>
