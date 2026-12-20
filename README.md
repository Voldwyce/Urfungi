<div align="center">

<img src="./docs/logo.png" width="140" alt="UrFungi logo" />

# 🍄 UrFungi

A social Android app for mushroom foragers: share your finds on a map, learn to identify species, cook them and chat with other foragers.

![Kotlin](https://img.shields.io/badge/Kotlin-0d1117?style=flat-square&logo=kotlin&logoColor=a97bff)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-0d1117?style=flat-square&logo=jetpackcompose&logoColor=4285f4)
![Firebase](https://img.shields.io/badge/Firebase-0d1117?style=flat-square&logo=firebase&logoColor=ffca28)
![Android](https://img.shields.io/badge/Android_8.1+-0d1117?style=flat-square&logo=android&logoColor=3ddc84)

</div>

## Features

- **Posts with photos:** take a picture with the in-app camera and share a find with likes and comments.
- **Map of finds:** every post is pinned on an OpenStreetMap map, with search.
- **Social:** explore users, send friend requests, 1‑to‑1 chat and group chats.
- **Mushroom guide:** a catalogue of species with descriptions and curiosities.
- **Quiz game:** test your knowledge, with a high‑score table.
- **Recipes and restaurants:** what to cook with your finds and where to eat them.
- **Weather:** current conditions for your area before heading out (OpenWeather).
- **Accounts:** email/password or Google sign‑in with Firebase Authentication.

## Tech stack

| Area | Used |
|---|---|
| UI | Kotlin, Jetpack Compose, Material 3, Navigation Compose |
| Backend | Firebase Auth, Cloud Firestore, Realtime Database, Storage |
| Maps & location | osmdroid (OpenStreetMap), Google Play Services Location |
| Camera & images | CameraX, Coil, Glide |
| Networking | Ktor client, kotlinx.serialization, Gson |

## Run it

1. Clone the repo and open it in Android Studio (Hedgehog or newer).
2. Create a Firebase project, add an Android app with the package `com.example.urfungi`, and put your own `google-services.json` in `app/`.
3. Enable Email/Password and Google sign‑in in Firebase Authentication, plus Firestore, Realtime Database and Storage.
4. Get a free [OpenWeather](https://openweathermap.org/api) key and set it in `app/src/main/res/values/apis.xml` as `ApiWeatherKey`.
5. Run on a device or emulator with Android 8.1 (API 27) or newer.

> The keys that used to live in this repo have been removed: bring your own Firebase project and API key.

## Team

Built as a team project with two classmates during my studies.
