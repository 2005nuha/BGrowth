<div align="center">
  <img src="docs/assets/cover.svg" alt="B-Growth — Run your business smarter" width="100%">

  <br>

  <img alt="Kotlin 2.0.21" src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=flat-square&logo=kotlin&logoColor=white">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white">
  <img alt="Android API 24+" src="https://img.shields.io/badge/Android-API%2024%2B-0F5D46?style=flat-square&logo=android&logoColor=white">
  <img alt="Retrofit" src="https://img.shields.io/badge/Retrofit-3.0.0-1F8A61?style=flat-square">
  <img alt="Architecture" src="https://img.shields.io/badge/Architecture-MVVM-1B2521?style=flat-square">

  <h3>Less paperwork. More clarity. Better business decisions.</h3>
  <p>A native Android application for managing the everyday operations of small businesses.</p>

  <a href="#product-overview">Overview</a> · <a href="#core-capabilities">Features</a> · <a href="#architecture">Architecture</a> · <a href="#getting-started">Getting started</a> · <a href="https://github.com/BGrowth-org">Project organization</a>
</div>

---

## Product overview

Small business owners need a practical way to keep track of products, stock, and sales without juggling disconnected records. **B-Growth** brings these core workflows into a single mobile experience, designed to make daily operations more manageable.

This repository contains the Android client of a collaborative software project. It combines a Compose-based interface with a REST API data layer and a token-based authentication flow.

<table>
<tr>
<td width="33%"><strong>01 · Organize</strong><br>Manage a product catalog and categories.</td>
<td width="33%"><strong>02 · Track</strong><br>Adjust inventory and monitor product availability.</td>
<td width="33%"><strong>03 · Sell</strong><br>Build a sales cart and record transactions.</td>
</tr>
</table>

## Core capabilities

| Module | Android implementation |
| :--- | :--- |
| Account & onboarding | Onboarding, registration, login, password reset and session-aware routing |
| Business setup | Retrieve or create a business profile |
| Products & categories | Product listing, search, category filtering, creation, editing and deletion |
| Inventory | Stock adjustment screens; API contracts for low-stock and out-of-stock queries |
| Record sales | Product search, multi-item cart, quantity and payment inputs, sale submission |
| Sales history | Interface and filter state; backend integration pending |
| Dashboard | Summary interface and sample states; live metrics integration pending |

> **Project status:** Development MVP. Capabilities above describe source-code implementation, not independently verified production readiness. Expense management, customer accounts, advanced reports and other backend features are not presented as completed Android workflows.

## Product experience

The existing onboarding artwork introduces the product vision. These are application assets, not screenshots of completed screens.

<table>
<tr>
<td align="center" width="33%"><img src="app/src/main/res/drawable/onboarding_1.png" width="185" alt="Onboarding artwork 1"><br><b>Run your business smarter</b></td>
<td align="center" width="33%"><img src="app/src/main/res/drawable/onboarding_2.png" width="185" alt="Onboarding artwork 2"><br><b>Track what matters</b></td>
<td align="center" width="33%"><img src="app/src/main/res/drawable/onboarding_3.png" width="185" alt="Onboarding artwork 3"><br><b>Grow with clear insights</b></td>
</tr>
</table>

The app's visual system uses a consistent green palette and Material 3 components.

| Primary | Secondary | Accent | Background |
| --- | --- | --- | --- |
| `#0F5D46` | `#1F8A61` | `#43C389` | `#F7F8F4` |

## Architecture

The Android client uses a layered, MVVM-style structure with feature-specific UI state, ViewModels, repositories and remote API interfaces.

```mermaid
flowchart LR
    A[Jetpack Compose] --> B[ViewModel]
    B --> C[Repository]
    C --> D[Retrofit / OkHttp]
    D --> E[REST Backend]
    B -->|StateFlow| A
    F[Session Manager] --> D
```

**Engineering highlights**

- Kotlin coroutines and StateFlow for asynchronous operations and observable UI state.
- Navigation Compose for feature and session-aware navigation.
- Separate public and authenticated networking clients.
- Bearer-token authentication with access/refresh token handling.
- Repository abstractions and typed API request/response models.

Read the [architecture and implementation notes](docs/architecture.md) for more detail.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Language | Kotlin 2.0.21 |
| UI | Jetpack Compose, Material 3 |
| State & lifecycle | ViewModel, StateFlow, Kotlin coroutines |
| Navigation | Navigation Compose |
| Networking | Retrofit 3.0.0, OkHttp 4.12.0, Gson |
| Session | SharedPreferences, bearer tokens |
| Build | Gradle, Android Gradle Plugin 8.11.2 |
| Android | Minimum SDK 24; compile and target SDK 36 |

## Project structure

```text
app/src/main/java/com/example/bgrowth/
├── data/
│   ├── model/          # API data models
│   ├── navigation/     # Routes and navigation graph
│   ├── remote/         # Retrofit interfaces and clients
│   ├── repository/     # Data access abstractions
│   └── session/        # Session management
└── ui/
    ├── onboarding/     # Product introduction
    ├── login/          # Authentication
    ├── register/       # Account creation
    ├── businesssetup/  # Business profile
    ├── dashboard/      # Summary interface
    ├── product/        # Catalog and inventory
    ├── sales/          # Record sales and history
    └── theme/          # Visual design system
```

## Getting started

**Prerequisites:** Android Studio with a compatible Gradle JDK (17 recommended for AGP 8.x), Android SDK 36, and an emulator or Android device running API 24 or later.

1. Clone the repository:

   ```bash
   git clone https://github.com/2005nuha/BGrowth.git
   cd BGrowth
   ```

2. Open the project in Android Studio and sync Gradle.
3. Review the backend endpoint configuration in [RetrofitClient.kt](app/src/main/java/com/example/bgrowth/data/remote/RetrofitClient.kt). Use an authorized development backend; do not commit credentials.
4. Select an emulator or device and run the `app` configuration.

Optional debug build command (macOS/Linux):

```bash
./gradlew assembleDebug
```

On Windows:

```powershell
.\gradlew.bat assembleDebug
```

Build and runtime verification are not represented as passing here. A reachable, compatible backend is required for connected workflows.

## Development roadmap

- [ ] Connect dashboard metrics and sales history to backend data.
- [ ] Verify the complete authentication, inventory and sale flows.
- [ ] Harden release networking, session storage and logging.
- [ ] Expand automated tests and publish verified screen captures.

## Project & contributors

**B-Growth** was developed as a collaborative project initiated by Nuha Alhaddad. The following credits describe the contributions to this Android repository, rather than ownership of the entire team project.

| Contributor | Role & contribution |
| --- | --- |
| [Nuha Alhaddad](https://github.com/2005nuha) | **Project Initiator & Lead Android Developer** — originated the product idea, led the Android implementation, developed its core features, and continued the API integration across the remaining screens. |
| [Baraa Elhdad](https://github.com/Baraaelh) | **Technical Contributor** — assisted with the initial backend integration of one Android screen ([integration commit](https://github.com/2005nuha/BGrowth/commit/86beaa37)). |

The project also benefited from the wider B-Growth team's work. See the organization and backend repository for the other components.

- [B-Growth organization](https://github.com/BGrowth-org)
- [Backend and API repository](https://github.com/BGrowth-org/Bach-end)
- [Android commit history](https://github.com/2005nuha/BGrowth/commits/main/)

---

<div align="center">
  <strong>B-Growth</strong> · Built for the everyday realities of small businesses.
</div>
