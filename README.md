<div align="center">

# 🚗 Car Hubs: My First Flutter App

**The very first Flutter app I built, from a live class on app bars, action buttons and named-route navigation.**

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.4-0175C2?logo=dart&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-8BC34A)
![Ostad](https://img.shields.io/badge/Ostad-Live%20Class-00B894)

### 🚀 [Open the live demo](https://mdfarhadhossenimon.netlify.app/first-app/)

</div>

---

## 📌 About

**Car Hubs** (`IntroApp`) is a beginner project from the **Ostad Flutter live class**. It's small on purpose: the goal was to learn how a Flutter app is put together and how to move between screens.

## ✨ What It Shows

- 🎨 A customized **AppBar**: cyan background, custom height, elevation and title spacing
- 🔘 Three **action buttons** in the app bar: 🔍 Search, ⚙️ Settings and ⋮ Menu
- 🧭 **Named routes** with `Navigator.pushNamed`
- 📋 A home list of product sections: *Discount Product*, *Product with review*, *Custom Product*, *Feature Product*
- 🧱 Three screens built from `StatelessWidget`s

## 🧭 Navigation

| Route | Screen | Opened from |
|---|---|---|
| `/` | **Home** (Car Hubs) | App start |
| `/settings` | **Settings** | ⚙️ icon |
| `/ThreeDotIcon` | **Menu** | ⋮ icon |

## 📚 What I Learned

- `MaterialApp`, `Scaffold` and `AppBar` basics
- `initialRoute` + the `routes` map
- `IconButton` with `onPressed` callbacks
- Laying out widgets with `Column`

## 🚀 Run It

```bash
git clone https://github.com/MdFarhadHossenImon/firstappofmine.git
cd firstappofmine
flutter pub get
flutter run
```

**Requirements:** Flutter SDK with Dart `>=3.4.3`.

## 📂 Project Structure

```text
lib/
└── main.dart   # IntroApp, Home, Settings and Menu screens
```

## 👨‍💻 Author

**Md Farhad Hossen Imon**: [GitHub](https://github.com/MdFarhadHossenImon) · [LinkedIn](https://www.linkedin.com/in/md-farhad-hossen-imon-403a25259/)

<div align="center">

🌱 Every expert was once a beginner. ⭐ Star if this brings back memories!

</div>
