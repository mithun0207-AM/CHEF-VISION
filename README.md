<div align="center">

# 🍳 ChefVision

### *Snap your fridge → Get AI-generated recipes instantly*

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Vite](https://img.shields.io/badge/Built%20with-Vite-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![Gemini AI](https://img.shields.io/badge/Powered%20by-Gemini%20AI-4285F4?logo=google&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

<br/>

**ChefVision** is an AI-powered web app that analyzes a photo of your fridge or pantry
and generates a complete recipe using **only the ingredients visible** — powered by Google Gemini's vision API.

[🚀 Live Demo](#) · [🐛 Report Bug](../../issues) · [✨ Request Feature](../../issues)

</div>

---

## ✨ Features

- 📸 **Drag & Drop or Click** to upload any fridge/pantry photo
- 🤖 **Google Gemini Vision AI** identifies ingredients automatically
- 🍽️ **Instant Recipe Generation** with ingredients, steps, prep time & servings
- ⚡ **Multiple Model Fallback** — tries `gemini-2.0-flash` → `gemini-1.5-pro` → `gemini-2.5-flash`
- 🔒 **API Key via `.env`** — never hardcoded, never committed
- 📱 **Responsive Design** — works on mobile and desktop

---

## 🛠️ Tech Stack

| Layer      | Technology                        |
|------------|-----------------------------------|
| Frontend   | Vanilla JS (ES Modules), HTML5, CSS3 |
| Build Tool | [Vite 5](https://vitejs.dev)      |
| AI API     | [Google Gemini](https://ai.google.dev) (`gemini-2.0-flash`) |
| Font       | Google Fonts — Poppins            |

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** v18 or higher
- A free **Gemini API key** → [Get one here](https://aistudio.google.com/app/apikey)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/chef-vision.git
cd chef-vision

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env
# → Open .env and paste your Gemini API key

# 4. Start development server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```bash
npm run build      # outputs to /dist
npm run preview    # preview the production build
```

---

## 📁 Project Structure

```
chef-vision/
├── index.html          # App shell & markup
├── main.js             # Core logic — image handling, Gemini API calls
├── style.css           # All styles (responsive)
├── vite.config.js      # Vite build configuration
├── .env.example        # Environment variable template
├── .gitignore
└── package.json
```

---

## ⚙️ Configuration

Create a `.env` file in the project root (copy from `.env.example`):

```env
VITE_GEMINI_API_KEY=your_gemini_api_key_here
```

> ⚠️ **Never commit your `.env` file.** It's listed in `.gitignore` by default.

---

## 🤝 Contributing

Contributions are what make the open-source community great. Any contributions you make are **greatly appreciated**.

1. Fork the project
2. Create your feature branch: `git checkout -b feature/AmazingFeature`
3. Commit your changes: `git commit -m 'feat: add AmazingFeature'`
4. Push to the branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## 📋 Roadmap

- [ ] Recipe history / saved recipes
- [ ] Dietary preference filters (vegan, gluten-free, etc.)
- [ ] Nutritional information per recipe
- [ ] Share recipe as image card
- [ ] PWA support (offline-capable)
- [ ] Multi-language recipe output

---

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

---

## 🙏 Acknowledgements

- [Google Gemini API](https://ai.google.dev/) — Multimodal AI vision
- [Vite](https://vitejs.dev/) — Lightning-fast build tooling
- [Google Fonts](https://fonts.google.com/) — Poppins typeface

---

<div align="center">
Made with ❤️ and 🍳 by <a href="https://github.com/YOUR_USERNAME">Your Name</a>
</div>
