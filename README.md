# 같이타요 (Tayo) — App 🚗

> Flutter app for campus carpool matching at Handong: post a ride, join one, split the fare.
> 한동대 학생 전용 카풀 매칭 앱입니다.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart_3.7-0175C2?style=flat-square&logo=dart&logoColor=white)

**Period:** 2025.04 – 2025.05 · **API:** [tayo_BE](https://github.com/naim-kim/tayo_BE)

| Member | Role |
|---|---|
| [Naim Kim](https://github.com/naim-kim) | Frontend + Backend |
| [Donggun Cho](https://github.com/Dongun614) | Frontend |

<!-- Add 2–3 screenshots here (home, create ride, my rides) -->

## Features

- **Sign-in** by email, with the user ID kept in shared preferences
- **Three ride types**: one-way carpool, fixed (recurring) carpool, and taxi share, each with its own create screen
- **Home feed** of upcoming rides, filterable by type
- **Room management** for hosts: see guests and track who has paid
- **My rides** and **usage history** in My Page

## Tech

go_router (navigation) · Provider (state) · http · shared_preferences · flutter_dotenv · flutter_screenutil

## Structure

```
lib/
├─ config/     routes, theme, text styles
├─ screens/    login · home · create (carpool / fixed / taxi) · manage · myrides · mypage
├─ services/   api_services, ride_services (REST calls to tayo_BE)
├─ providers/  auth
└─ widgets/    shared scaffold and menu bar
```

## Run

```bash
# .env → API base URL of tayo_BE
flutter pub get
flutter run
```
