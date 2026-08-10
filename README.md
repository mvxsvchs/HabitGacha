# 🌸 Lumaka Sticker Quest

**A cozy Android app that turns everyday tasks into small achievements.**

Lumaka Sticker Quest combines a simple task system with **gamification, collectible stickers and a Bingo board** to make everyday goals feel more rewarding.

The idea is simple:
**Complete tasks → earn points → unlock stickers → fill your Bingo board. ✨**

---

## ✨ Concept

Lumaka Sticker Quest is designed for people who sometimes struggle with motivation and want a more playful way to approach everyday tasks.

Instead of focusing only on productivity, the app aims to make completing small tasks feel like a game.

### 🎮 The core loop

```text
Create a task
     ↓
Complete the task
     ↓
Earn points
     ↓
Unlock sticker sets
     ↓
Collect & place stickers
     ↓
Complete your Bingo board 🎉
```

---

## 🧩 Planned Features

* 📋 **Task Management**

  * Create and manage personal tasks
  * Track completed tasks

* ⭐ **Reward System**

  * Earn points by completing tasks
  * Use points to unlock rewards

* 🌟 **Sticker Collection**

  * Unlock different sticker sets
  * Collect and customize your personal collection

* 🎲 **Bingo Board**

  * Place collected stickers on your board
  * Create additional goals through playful progression

* 🎨 **Cozy UI**

  * Soft pastel visual design
  * Peach & Lavender color palette
  * Modern Material 3 components

* 🌙 **Theme Support**

  * Light mode
  * Dark mode
  * In-app theme toggle

---

## 🛠️ Tech Stack

| Technology                | Usage                    |
| ------------------------- | ------------------------ |
| 🟣 **Kotlin**             | Application development  |
| 🎨 **Jetpack Compose**    | Declarative UI           |
| 🧱 **Material 3**         | UI components & theming  |
| 🧭 **Navigation Compose** | Screen navigation        |
| 💉 **Hilt**               | Dependency injection     |
| 🗄️ **Room**              | Local database           |
| 🌐 **Retrofit**           | API communication        |
| 🔄 **Moshi**              | JSON serialization       |
| ⚙️ **KSP**                | Kotlin symbol processing |
| 🏗️ **Gradle Kotlin DSL** | Build configuration      |

---

## 🏗️ Architecture

The project is being built with a modern Android architecture designed to keep the application maintainable as new features are added.

```text
┌─────────────────────────────┐
│        Jetpack Compose      │
│          UI Layer           │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│        ViewModels           │
│     State & UI Logic        │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│       Repository Layer      │
└──────────────┬──────────────┘
               │
        ┌──────┴──────┐
        ▼             ▼
   Room Database   REST API
```

The project uses **Jetpack Compose, Room, Retrofit and Hilt** as the foundation for the application.

---

## 📱 Requirements

* **Android 12 / API 31 or higher**
* Android Studio
* JDK 11+

The current project targets **Android API 36** and has a minimum SDK of **31**.

---

## 🚀 Getting Started

### Clone the repository

```bash
git clone https://github.com/mvxsvchs/LumakaStickerQuest.git
cd LumakaStickerQuest
```

### Open the project

Open the project in **Android Studio** and let Gradle synchronize the dependencies.

### Run

Connect an Android device or start an Android emulator with **Android 12 / API 31 or newer**.

Then run the `app` configuration from Android Studio.

---

## 🚧 Project Status

> **Work in Progress 🚀**

Lumaka Sticker Quest is currently under active development.

The current focus is on building the **Android foundation, navigation, theme and initial screens**. The sticker collection, reward system and Bingo mechanics are being developed as the project progresses.

### Roadmap

* [x] Android project setup
* [x] Jetpack Compose setup
* [x] Material 3
* [x] Navigation foundation
* [x] Theme foundation
* [ ] Task management
* [ ] Points & reward system
* [ ] Sticker collection
* [ ] Sticker sets
* [ ] Bingo board
* [ ] Persistent user progress
* [ ] Polish & animations

---

## 💡 Why Lumaka?

Productivity apps are everywhere.

Lumaka Sticker Quest takes a different approach by making everyday progress **visible, collectible and rewarding**.

The goal isn't to turn every task into a grind.

It's about making small wins feel like **actual wins**. 🌸

---

## 🤝 Feedback & Contributions

Ideas, feedback and contributions are welcome.

Feel free to open an issue or submit a pull request if you have an idea for improving Lumaka Sticker Quest.

---

## 👨‍💻 Author

**Maximilian Joppien**

[![GitHub](https://img.shields.io/badge/GitHub-mvxsvchs-181717?style=flat\&logo=github)](https://github.com/mvxsvchs)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Maximilian%20Joppien-0A66C2?style=flat\&logo=linkedin)](https://www.linkedin.com/in/maximilian-joppien-5b784b287/)

---

<p align="center">
  Made with 🌸, Kotlin & way too many stickers.
</p>
