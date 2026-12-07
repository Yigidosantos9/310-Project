<div align="center">

# 🪐 Spacy Notes

**A space-themed, gamified study app for students: shared notes, team tasks and Pomodoro focus sessions in one place.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Riverpod](https://img.shields.io/badge/Riverpod-00B4AB?style=for-the-badge)

<img src="docs/banner.png" alt="Spacy Notes screens" width="100%">

*CS310 Mobile Application Development · Sabancı University · Spring 2025*

</div>

---

## About

Students take fewer notes in class and find it harder to stay focused than they used to. Spacy Notes tries to fix that by making studying feel like a game you play with your friends.

You form a team, share notes by course, split up tasks, and run Pomodoro "missions". Every minute you study earns **StarPoints**, which you can spend in the in-app market on new planets, profile pictures and color palettes. Your profile shows how long you've worked, how many tasks you've finished and the badges you've earned.

Most productivity apps cover one of these things (notes, tasks *or* focus timers) and are built for one person. Spacy Notes puts all three together and is designed around groups.

## Features

| | |
|---|---|
| 🔐 **Authentication** | Email/password sign-up and login with Firebase Auth |
| 👨‍🚀 **Profile** | Nickname, avatar, total time worked, tasks completed, earned badges and StarPoint balance |
| 🌕 **Pomodoro missions** | Set a work duration and start a "mission". The moon fills from new to full as you work, the astronaut's mood changes between work and "docking breaks", and your work time is saved to your profile |
| 🚀 **Teams** | Create a team with a name, description and settings, or join one with a team code. The team page shows members, tasks and permissions |
| ✅ **Group tasks** | Add, complete and delete shared or personal tasks for a team |
| 📒 **Shared notes** | Notes are organized as **Group → Course (each course is a planet) → Notes**, so you only see the notes your group wrote for that course |
| ✏️ **Note editor** | Write a note, pick its course (planet) and the team it belongs to, then save or cancel |
| 🛒 **Market** | Spend StarPoints on planets, profile pictures and color palettes |

## Screenshots

> The screens below are from the Figma design the app was built from.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/splash.png" width="200"><br><sub>Splash</sub></td>
    <td align="center"><img src="docs/screenshots/login.png" width="200"><br><sub>Log in</sub></td>
    <td align="center"><img src="docs/screenshots/signup.png" width="200"><br><sub>Sign up</sub></td>
    <td align="center"><img src="docs/screenshots/profile.png" width="200"><br><sub>Profile</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/pomodoro-running.png" width="200"><br><sub>Pomodoro: running</sub></td>
    <td align="center"><img src="docs/screenshots/pomodoro-progress.png" width="200"><br><sub>Pomodoro: moon filling up</sub></td>
    <td align="center"><img src="docs/screenshots/teams.png" width="200"><br><sub>My teams</sub></td>
    <td align="center"><img src="docs/screenshots/group-tasks.png" width="200"><br><sub>Group tasks</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/create-team.png" width="200"><br><sub>Create team</sub></td>
    <td align="center"><img src="docs/screenshots/join-team.png" width="200"><br><sub>Join team</sub></td>
    <td align="center"><img src="docs/screenshots/groups.png" width="200"><br><sub>Select group</sub></td>
    <td align="center"><img src="docs/screenshots/courses.png" width="200"><br><sub>Courses as planets</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/notes.png" width="200"><br><sub>Notes</sub></td>
    <td align="center"><img src="docs/screenshots/new-note.png" width="200"><br><sub>New note</sub></td>
    <td align="center"><img src="docs/screenshots/new-note-course-picker.png" width="200"><br><sub>Picking a course</sub></td>
    <td align="center"><img src="docs/screenshots/team-detail.png" width="200"><br><sub>Team details</sub></td>
  </tr>
</table>

## How the app fits together

```
Splash → Login / Sign up → Profile (home)
                              ├── 📄 Notes:    Groups → Courses (planets) → Notes → Note
                              ├── ➕ New note
                              ├── 🕒 Pomodoro
                              ├── Teams → Team details → Group tasks
                              │        ├── Join team
                              │        └── Create team
                              └── Market
```

## Tech stack

- **Flutter / Dart** for one codebase on Android and iOS (it also builds for web and desktop)
- **Firebase Authentication** for accounts
- **Cloud Firestore** for users, teams, tasks, courses and notes
- **Riverpod** for state management, including the Pomodoro session and the market
- **flutter_svg** for the moon phases and badges, and a custom pixel-style font (Jersey 25)

## Project structure

```
spacy_notes/
├── lib/
│   ├── main.dart              # Firebase init, theme, routes
│   ├── screens/               # One file per page (profile, pomodoro, teams, notes, market…)
│   ├── providers/             # Riverpod providers and Firestore services
│   │   └── market_providers/  # Market data and purchases
│   ├── models/                # User, Team, Task, Course, Note
│   ├── CustomWidgets/         # App bar, team card, text and menu widgets
│   ├── widgets/market_widgets/
│   └── core/constants/        # Color palette
└── assets/                    # Logo, astronaut, moon phases, badges, font
```

## Getting started

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart 3.7 or newer) and an emulator or device.

```bash
git clone https://github.com/BerkayKsgn/Spacy_Notes.git
cd Spacy_Notes/spacy_notes
flutter pub get
flutter run
```

The repo already includes the Firebase config for the course project. To use your own backend, create a Firebase project, enable Email/Password sign-in and Firestore, and regenerate the config with `flutterfire configure`.

## Team

Built by Group 5 for CS310 at Sabancı University:

- Kerem Karadeniz
- Doğukan Bayhan
- Furkan Yiğit Bakım
- Saghar Yeganehparast
- Berkay Kesgin
