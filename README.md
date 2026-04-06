# 🏆 Score Keeper

A SwiftUI score-keeping app for tracking multiple players or teams — demonstrating `@State` arrays, dynamic list management, and score increment/decrement controls.

---

## 🤔 What this is

This project builds a multi-player score tracker in SwiftUI: adding and removing players, incrementing and decrementing individual scores, and highlighting the current leader. It's a practical example of managing a `@State` array of model objects and rendering them in a live-updating `List`.

## ✅ Why you'd use it

- **@State array** — manage a dynamic list of players with add/remove
- **Score controls** — `+` and `−` buttons per row that mutate individual player scores
- **Leader highlight** — conditionally styles the highest-scoring player
- **ForEach with binding** — mutates individual items in a `@State` array from within a `List`
- **Edit mode** — swipe-to-delete and reorder support

## 📺 Watch on YouTube

[![Watch on YouTube](https://img.shields.io/badge/YouTube-Watch%20the%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/E_vqv2JknW0)

> This project was built for the [NoahDoesCoding YouTube channel](https://www.youtube.com/@NoahDoesCoding97).

---

## 🚀 Getting Started

### 1. Clone the Repo
```bash
git clone https://github.com/NDCSwift/ScoreKeeper.git
cd ScoreKeeper
```

### 2. Open in Xcode
- Double-click `ScoreKeeper2.xcodeproj`

### 3. Set Your Development Team
In Xcode: **TARGET → Signing & Capabilities → Team**

### 4. Update the Bundle Identifier
Change `com.example.MyApp` to a unique identifier (e.g., `com.yourname.ScoreKeeper`).

---

## 🛠️ Notes

- If you see a code signing error, check that Team and Bundle ID are set.

## 📦 Requirements

- iOS 16+
- Xcode 15+
- Swift 5.9+

---

📺 [Watch the guide on YouTube](https://youtu.be/E_vqv2JknW0)
