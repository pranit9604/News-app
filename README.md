<p align="center">
  <img src="docs/banner.png" alt="News App – latest headlines by topic, powered by NewsAPI" width="100%" />
</p>

<h1 align="center">📰 News App</h1>

<p align="center">
  A lightweight news reader built with plain <b>HTML</b>, <b>CSS</b> and <b>JavaScript</b> that pulls live articles from <a href="https://newsapi.org/">NewsAPI</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/API-NewsAPI-0b1d33" alt="NewsAPI" />
</p>

---

## ✨ Features

- 🇮🇳 **Top stories on load** – opens with the latest news about India
- 🗂️ **Topic tabs** – one click for **IPL**, **Finance** or **Politics**, with the active tab highlighted
- 🔎 **Search** – look up news on any keyword (e.g. "Science")
- 🃏 **News cards** – image, source, publish date/time and a short description
- ↗️ **Read more** – click a card to open the full article in a new tab
- 🔄 **Logo reload** – click the logo to go back to the home feed
- No frameworks, no build step – just open `index.html`

## 🛠️ Tech Stack

| Area      | Technology |
| --------- | ---------- |
| Markup    | HTML5 with a `<template>` element for news cards |
| Styling   | CSS3 (Flexbox, hover effects) |
| Logic     | Vanilla JavaScript (`fetch`, `async/await`, DOM cloning) |
| Data      | [NewsAPI](https://newsapi.org/) `/v2/everything` endpoint |

## ⚙️ How It Works

1. On page load, `fetchNews("India")` calls NewsAPI.
2. `bindData()` clears the grid and clones the card `<template>` for every article that has an image.
3. `fillDataInCard()` fills in the image, title, source, date and description, and adds a click handler that opens the article.
4. The topic tabs and search bar call `fetchNews()` again with a new query.

## 📂 Project Structure

```
News-app/
├── index.html     # Layout, navbar, card template
├── style.css      # Styles
├── script.js      # API calls and rendering
└── assests/
    └── logo.png
```

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/pranit9604/News-app.git
cd News-app
```

2. Get a free API key from **[newsapi.org](https://newsapi.org/register)**.
3. Put your key in `script.js`:

   ```js
   const API_KEY = "YOUR_NEWSAPI_KEY";
   ```

4. Serve the folder locally – for example with the VS Code **Live Server** extension, or:

   ```bash
   npx serve .
   ```

   Then open the address it prints (for example http://localhost:3000).

> **Note:** NewsAPI's free *Developer* plan only allows requests from `localhost`. A deployed copy
> (for example on GitHub Pages or Netlify) needs a paid plan or a small backend proxy to call the API.

## 🗺️ Possible Improvements

- Show headlines on the cards (the title currently isn't written into the card)
- Move the API key to a serverless function so it isn't exposed in the browser
- Add a loading spinner and an empty-results message
- Dark mode

## 👤 Author

**Pranit Kakan** – [@pranit9604](https://github.com/pranit9604)

If you like this project, please give it a ⭐!
