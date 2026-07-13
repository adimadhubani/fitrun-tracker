# 🏃 FitRun – Running Tracker App

A modern Android Running Tracker application built using **Kotlin** following the **MVVM Architecture**. FitRun helps users track their running sessions in real-time, visualize their routes on Google Maps, monitor performance, and store running history locally.

---

## 📱 Features

- 🗺️ Real-time GPS tracking
- 📍 Live route visualization using Google Maps
- ⏱️ Track run duration
- 📏 Calculate distance covered
- ⚡ Live pace calculation
- 🔥 Calories burned estimation
- 💾 Store run history locally using Room Database
- 📊 View previous runs
- 🔄 Foreground Service for continuous tracking
- 📱 Responsive Material UI
- ⚡ Offline support

---

## 🚀 Tech Stack

| Category | Technology |
|----------|------------|
| Language | Kotlin |
| Architecture | MVVM |
| Database | Room Database |
| Networking | Coroutines |
| Maps | Google Maps SDK |
| Location | Fused Location Provider |
| UI | RecyclerView, Material Design |
| Async | Kotlin Coroutines |
| Dependency Injection | Hilt *(if used)* |
| Lifecycle | LiveData / ViewModel |

---

## 📂 Project Structure

```
FitRun
│
├── data
│   ├── database
│   ├── repository
│   └── models
│
├── ui
│   ├── fragments
│   ├── adapters
│   └── activities
│
├── services
│
├── utils
│
└── di
```

---

## ✨ Screenshots

| Home | Tracking | Statistics |
|------|----------|------------|
| Add Screenshot | Add Screenshot | Add Screenshot |

---

## 🛠️ Installation

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/FitRun.git
```

### Open Project

```
Android Studio
↓
Open Existing Project
↓
Select FitRun Folder
```

### Configure Google Maps API

Add your API key inside:

```
local.properties
```

```
MAPS_API_KEY=YOUR_API_KEY
```

Run the project 🚀

---

## 📊 App Workflow

```
Start Run
      │
      ▼
Track Location
      │
      ▼
Calculate Distance
      │
      ▼
Draw Polyline
      │
      ▼
Save Run
      │
      ▼
Room Database
      │
      ▼
History Screen
```

---

## 🎯 Future Improvements

- Google Sign In
- Dark Mode
- Weather Integration
- Leaderboard
- Cloud Backup
- Monthly Analytics
- Export GPX
- Fitness Goals
- Push Notifications

---

## 📚 What I Learned

- MVVM Architecture
- Repository Pattern
- Google Maps SDK
- Fused Location Provider
- Foreground Services
- Room Database
- RecyclerView
- Coroutines
- Android Lifecycle
- Material Design

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

Feel free to fork this repository and submit a pull request.

---

## 📄 License

This project is intended for learning and portfolio purposes.


---

⭐ If you like this project, don't forget to star the repository!
