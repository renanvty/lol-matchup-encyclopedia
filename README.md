# 🛡️ LoL Matchup Encyclopedia

> A modern, mobile-first encyclopedia for **League of Legends matchups**, designed to help players make better decisions during Champion Select and Loading Screen.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-v4-06B6D4?logo=tailwindcss)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 About

**LoL Matchup Encyclopedia** is a web application that provides quick and easy access to matchup information for **League of Legends** champions.

Unlike traditional matchup websites that require navigating through multiple pages, this project focuses on **fast consultation** during Champion Select or the Loading Screen.

Choose:

> **Your Champion** vs **Enemy Champion**

and instantly receive:

- ✅ Matchup difficulty
- 🎯 Golden Rule
- ⚔️ Laning tips
- 🛠️ Recommended runes & items
- 📝 Quick strategic summary

It also includes a **Counter Finder**, allowing players to select an enemy champion and instantly see which champions perform best against them.

---

## ✨ Features

### 🎮 Matchup Guide

- Champion vs Champion lookup
- Matchup status
  - 🟢 Favorable
  - 🟡 Skill Matchup
  - 🔴 Unfavorable
- Golden Rule
- Early / Mid / Late laning advice
- Rune suggestions
- Item suggestions
- Match summary

---

### 🧠 Counter Finder

Choose:

- Lane
- Enemy Champion

The app categorizes champions into:

- ✅ Counters
- ⚖️ Playable
- ❌ Avoid

Optionally filter only your personal champion pool.

---

### ✏️ Matchup Editor

Every matchup can be edited directly inside the application.

Changes are stored locally using **LocalStorage**, allowing players to customize guides without modifying the source code.

Features include:

- Edit matchup information
- Mark draft guides as reviewed
- Restore original guide
- Export updated `matchups.json`

---

### 📱 Mobile First

The interface was designed primarily for smartphones, making it easy to use during:

- Champion Select
- Loading Screen
- Between games

---

## 🛠 Tech Stack

- React
- TypeScript
- Vite
- Tailwind CSS v4
- Lucide React

---

## 📂 Project Structure

```
src/
│
├── App.tsx              # Main application
├── matchups.json        # Complete matchup database
├── champions.json       # Champion list
├── difficulty.json      # Difficulty estimation database
└── matchupsData.ts      # Types, helpers and utilities
```

---

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/renanvty/lol-matchup-encyclopedia.git
```

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

---

## 📊 Current Database

- 🎮 173 Champions
- ⚔️ 225 Detailed Matchup Guides
- 🧩 Difficulty estimates for every lane
- 📚 Champion database powered by Riot Data Dragon IDs

---

## 📈 Roadmap

- [ ] Full PWA support
- [ ] Offline mode
- [ ] Search improvements
- [ ] Better matchup validation
- [ ] More champion guides
- [ ] Additional lane coverage
- [ ] Import / Export matchup database
- [ ] Advanced filtering
- [ ] Statistics dashboard

---

## ⚠️ Disclaimer

Some matchup guides are currently marked as **Draft** and should be considered preliminary.

The application allows community refinement through the built-in editor, making it easy to improve matchup quality over time.

---

## 📸 Screenshots

> *(Coming soon)*

---

## 🤝 Contributing

Contributions are welcome!

Feel free to open an Issue or submit a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Renan Ramos**

- GitHub: https://github.com/renanvty
- LinkedIn: https://www.linkedin.com/in/renan-dev/
