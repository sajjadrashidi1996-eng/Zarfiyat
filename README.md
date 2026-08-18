# ظرفیت (Zarfiyat) — Native Android MVP

This is an Android-only native application. There is no WebView and no HTML dependency.

## Main MVP features
- Persian RTL UI
- Soft green/teal visual theme
- Splash screen using the provided ظرفیت logo
- Bottom navigation: Home, Search, Requests, Messages, Profile
- Province/city filters
- Ratings and review counts
- Real industrial-equipment photographs in listing cards
- Availability time and price
- Listing detail screen
- New request dialog
- Firebase Authentication SDK + repository skeleton
- Room Database entities/DAO/database skeleton
- Google Maps SDK + Compose dependency and API-key placeholder
- MVVM ViewModel skeleton
- Retrofit backend API contract

## Build
The project uses Android Gradle Plugin 8.11.1 and Gradle 8.13. Android's compatibility table requires Gradle 8.13 for AGP 8.11.x.

Run on Windows:
`gradlew.bat assembleDebug`

The first run downloads the Gradle wrapper JAR and Gradle distribution.

## Cloud build
Upload the whole project ZIP, not the `app` folder alone. The root contains `settings.gradle.kts`, `build.gradle.kts`, `gradlew`, and the `app` module.
