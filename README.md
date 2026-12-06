<div align="center">

# Social Media UI Component Catalog

### A modular Android UI library built with Jetpack Compose

<p>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"/>
  <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose"/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/Material_3-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white" alt="Material 3"/>
</p>

<p>
  <img src="https://img.shields.io/badge/Min_SDK-24-555555?style=flat-square"/>
  <img src="https://img.shields.io/badge/Target_SDK-35-555555?style=flat-square"/>
  <img src="https://img.shields.io/badge/Version-1.0-555555?style=flat-square"/>
</p>

<p>
  An exploration of declarative Android UI development through
  reusable social media interface components.
</p>

<a href="#overview">Overview</a> •
<a href="#component-catalog">Components</a> •
<a href="#technology-stack">Technology</a> •
<a href="#getting-started">Getting Started</a>

</div>

---

## Overview

Social Media UI Component Catalog is a native Android project
focused on building reusable, modular interface components using
Kotlin and Jetpack Compose.

The project explores common interaction patterns and visual elements
found in modern social media applications, including content feeds,
user profiles, stories, messaging and notifications.

Rather than implementing a complete social networking platform,
the project concentrates on UI composition, component reusability,
visual consistency and maintainable code organization.

## Component Catalog

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Content & Feed</h3>
      <ul>
        <li>Post Item</li>
        <li>Post List</li>
        <li>Post Grid</li>
        <li>Post Information Row</li>
        <li>Comment Input Bar</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>User Profiles</h3>
      <ul>
        <li>Profile Biography</li>
        <li>Profile Statistics</li>
        <li>Profile Suggestion Card</li>
        <li>Circular Profile Image</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Stories & Activity</h3>
      <ul>
        <li>Story Item</li>
        <li>Story List</li>
        <li>Live Status Badge</li>
        <li>Notification Item</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Communication & Navigation</h3>
      <ul>
        <li>Message Preview Card</li>
        <li>Search Bar</li>
        <li>Home Header</li>
        <li>Application Branding</li>
      </ul>
    </td>
  </tr>
</table>

## Technology Stack

| Technology | Purpose |
| :--- | :--- |
| **Kotlin** | Primary programming language |
| **Jetpack Compose** | Declarative native UI development |
| **Material Design 3** | UI components and theming |
| **Android SDK 35** | Android application development |
| **Gradle Kotlin DSL** | Build and dependency management |
| **Compose Preview** | Component visualization during development |
| **Android Studio** | Development environment |

## Project Structure

```text
app/src/main/
├── java/de/syntax_institut/komponentenkatalog/
│   ├── MainActivity.kt
│   └── ui/
│       ├── components/
│       │   ├── PostItem.kt
│       │   ├── PostList.kt
│       │   ├── PostGrid.kt
│       │   ├── StoryItem.kt
│       │   ├── StoryList.kt
│       │   ├── ProfileBio.kt
│       │   ├── ProfileStats.kt
│       │   ├── MessagePreviewCard.kt
│       │   ├── NotificationItem.kt
│       │   ├── ComponentPreviews.kt
│       │   └── ...
│       └── theme/
│           ├── Color.kt
│           ├── Theme.kt
│           └── Type.kt
└── res/
    ├── drawable/
    ├── values/
    └── mipmap/
```

The project separates individual UI components from application-level
theming, allowing components to be maintained and developed independently.

## Development Focus

- Declarative UI development with Jetpack Compose
- Reusable and modular composable functions
- Component-based interface design
- Material Design 3 theming
- UI composition and layout organization
- Component visualization using Compose previews
- Maintainable Android project structure

## Getting Started

### Requirements

- Android Studio
- Android SDK 35
- JDK 17
- Android emulator or physical device running Android 7.0 or newer

### Installation

Clone the repository:

```bash
git clone https://github.com/arj4ng/SocialMedia-Jetpack-ComponentsCatalog.git
cd SocialMedia-Jetpack-ComponentsCatalog
```

Open the project in Android Studio, synchronize the Gradle dependencies
and run the application on an emulator or connected Android device.

Alternatively, build the debug APK from the terminal:

```bash
./gradlew assembleDebug
```

## Project Scope

This project was developed as part of my Android application
development training at Syntax Institut.

It serves as a practical demonstration of native Android UI
development and reusable component design. Backend services,
authentication and real-time social networking functionality
are outside the scope of this project.

---

<div align="center">

### Author

**Arjang Khademi**

Software Developer · UI/UX Design · Creative Technology

<a href="https://github.com/arj4ng">
  <img src="https://img.shields.io/badge/GitHub-arj4ng-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<br/><br/>

<sub>Built with Kotlin and Jetpack Compose.</sub>

</div>
