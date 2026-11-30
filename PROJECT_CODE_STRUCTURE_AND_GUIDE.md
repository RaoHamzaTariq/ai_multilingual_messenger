# AI Multilingual Messenger — Complete Code Structure & Architecture Guide

Welcome to the definitive guide to the **AI Multilingual Messenger** codebase. This document is designed to teach you how the entire application is structured, how data flows between the Flutter frontend, Supabase database, and FastAPI backend, and how each Dart class and Python module functions.

---

## Table of Contents
1. [High-Level Architecture & Philosophy](#1-high-level-architecture--philosophy)
2. [End-to-End System Data Flow](#2-end-to-end-system-data-flow)
3. [Project Directory Layout](#3-project-directory-layout)
4. [Dart / Flutter Codebase Deep Dive (`lib/`)](#4-dart--flutter-codebase-deep-dive-lib)
   - [Entry Point & Application Shell](#entry-point--application-shell)
   - [Core Infrastructure (`lib/core/`)](#core-infrastructure-libcore)
   - [Data Models (`lib/models/`)](#data-models-libmodels)
   - [Services Layer (`lib/services/`)](#services-layer-libservices)
   - [State Management: Providers (`lib/providers/`)](#state-management-providers-libproviders)
   - [User Interface: Screens (`lib/screens/`)](#user-interface-screens-libscreens)
   - [Reusable UI Components (`lib/widgets/`)](#reusable-ui-components-libwidgets)
5. [Backend Microservice Deep Dive (`backend/`)](#5-backend-microservice-deep-dive-backend)
6. [Database & Security Architecture (`supabase_schema.sql`)](#6-database--security-architecture-supabase_schemasql)
7. [Essential Flutter & Dart Concepts (Student Cheat Sheet)](#7-essential-flutter--dart-concepts-student-cheat-sheet)
8. [Build & Deployment Workflows](#8-build--deployment-workflows)

---

## 1. High-Level Architecture & Philosophy

The project is built on three pillars:

```
┌────────────────────────────────────────────────────────┐
│                   Flutter Mobile App                   │
│          (Pure Dart, Provider State Management)        │
└──────────────┬──────────────────────────┬──────────────┘
               │                          │
        (Direct DB/Realtime)        (AI Translation Only)
               │                          │
               ▼                          ▼
┌──────────────────────────────┐  ┌──────────────────────────────┐
│       Supabase Cloud         │  │     FastAPI Microservice     │
│  - PostgreSQL with RLS       │  │       (Hosted on Vercel)     │
│  - Supabase Auth (JWT)       │  │  - Verifies Supabase JWT     │
│  - Realtime WebSockets       │  │  - Per-User Rate Limiting    │
│  - Audio Storage Buckets     │  │  - Groq API (Text Engine)    │
└──────────────▲───────────────┘  │  - Gemini API (Voice Engine) │
               │                  └──────────────┬───────────────┘
               │                                 │
               └──────── (Caches Results) ───────┘
```

### Core Design Rules
1. **Separation of Concerns:**
   - Flutter communicates **directly with Supabase** for authentication, sending messages, fetching friends, and streaming real-time chat updates.
   - Flutter calls the **FastAPI backend only for translation**.
2. **Resilience & Non-Blocking Messaging:**
   - Sending a message **never** waits for translation. The original text or voice note is delivered instantly.
   - Translation occurs asynchronously on the receiver's device. If translation fails (due to network, rate limits, or API outages), the app falls back to displaying the original message.
3. **Zero Secret Leakage:**
   - No AI API keys (Groq or Gemini) or Supabase Service Role keys exist in the Flutter app.
   - Flutter only holds public anon keys passed during compilation via `--dart-define`.
4. **Clean, Predictable State:**
   - Built using Flutter's native `Provider` pattern (`ChangeNotifier`). No heavy boilerplate libraries (no Bloc, no Riverpod code generation, no GetX).

---

## 2. End-to-End System Data Flow

### A. Real-Time Text Message Flow
```mermaid
sequenceDiagram
    autonumber
    actor Alice as Alice (Sender)
    participant AppA as Alice's App
    participant DB as Supabase DB & Realtime
    participant AppB as Bob's App
    participant API as FastAPI Backend
    participant Groq as Groq AI (GPT-OSS-120B)
    actor Bob as Bob (Receiver)

    Alice->>AppA: Types "Hello, how are you?" and hits Send
    AppA->>DB: INSERT INTO messages (sender_id, receiver_id, content)
    Note over AppA,DB: Instant delivery (untranslated)
    DB-->>AppB: Realtime WebSocket Event (New Message inserted)
    AppB->>DB: Check translations table for (message_id, Bob's language)
    alt Translation already cached
        DB-->>AppB: Return cached translation
    else Not cached
        AppB->>API: POST /translate/text (Bearer JWT, message_id, target_lang='es')
        API->>API: Verify JWT + Check Rate Limit
        API->>Groq: Prompt: Translate "Hello, how are you?" to Spanish
        Groq-->>API: "Hola, ¿cómo estás?" (Detected: English)
        API->>DB: INSERT INTO translations (message_id, translated_text, ...)
        API-->>AppB: Return JSON response
    end
    AppB->>Bob: Display Message Bubble (Original + Translated Spanish)
```

### B. Voice Note Flow
```mermaid
sequenceDiagram
    autonumber
    actor Alice as Alice (Sender)
    participant AppA as Alice's App
    participant Storage as Supabase Storage
    participant DB as Supabase DB
    participant AppB as Bob's App
    participant API as FastAPI Backend
    participant Gemini as Gemini AI (3.1-Flash-Lite)
    actor Bob as Bob (Receiver)

    Alice->>AppA: Records voice message (up to 60s)
    AppA->>Storage: Upload .m4a audio file to 'voice-messages' bucket
    AppA->>DB: INSERT INTO messages (content_type='voice', media_url=storage_url)
    DB-->>AppB: Realtime WebSocket Event (New Voice Message)
    AppB->>API: POST /translate/voice (message_id, media_url, target_lang='ur')
    API->>Storage: Download raw audio
    API->>Gemini: Single Pass: Transcribe + Detect Language + Translate
    Gemini-->>API: Transcript + Urdu Translation
    API->>DB: Cache result in translations table
    API-->>AppB: Return JSON
    AppB->>Bob: Displays Audio Player with Playback + Urdu Subtitles
```

---

## 3. Project Directory Layout

```
ai_multilingual_messenger/
├── .github/workflows/          # GitHub Actions CI/CD workflows
│   └── build_apk.yml          # Automated Android Release APK build
├── android/                   # Android native platform project
│   ├── app/build.gradle.kts   # Android app-level Gradle build file
│   └── settings.gradle.kts    # Plugin management & repositories
├── backend/                   # FastAPI Python translation microservice
│   ├── main.py                # API router and entry point
│   ├── auth.py                # Supabase JWT validator
│   ├── rate_limit.py          # Sliding-window rate limiter
│   ├── translate_text.py      # Groq translation integration
│   ├── translate_voice.py     # Gemini multimodal voice processor
│   ├── supabase_client.py     # Supabase admin client for caching
│   ├── requirements.txt       # Python dependencies
│   └── vercel.json            # Vercel deployment configuration
├── database/
│   └── supabase_schema.sql    # Complete PostgreSQL schema & RLS rules
├── instructions/              # Architectural specs & phase requirements
├── lib/                       # Flutter / Dart Application Source Code
│   ├── main.dart              # Application bootstrap & provider setup
│   ├── app.dart               # MaterialApp, routes & theme integration
│   ├── core/                  # Constants, theme data & color palettes
│   ├── models/                # Typed Dart entity classes
│   ├── providers/             # ChangeNotifier state management layer
│   ├── screens/               # Screen widgets (views)
│   ├── services/              # External boundary services (Supabase, Audio, API)
│   └── widgets/               # Modular UI building blocks
├── pubspec.yaml               # Flutter package configuration & assets
└── README.md                  # Project overview & quickstart
```

---

## 4. Dart / Flutter Codebase Deep Dive (`lib/`)

### Entry Point & Application Shell

#### `lib/main.dart`
The bootstrap file of the Flutter app.
- **`main()` Function:**
  1. Calls `WidgetsFlutterBinding.ensureInitialized()` to allow asynchronous services to initialize before widgets render.
  2. Reads compile-time environment variables (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `BACKEND_URL`) passed via `--dart-define`.
  3. Initializes the global `Supabase.initialize(...)` singleton.
  4. Wraps the app in a `MultiProvider` tree to register global state providers (`AuthProvider`, `ChatProvider`, `FriendsProvider`, `ThemeProvider`).
- **Dependency Tree:**
  ```dart
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => ThemeProvider()),
        ChangeNotifierProvider(create: (_) => AuthProvider(supabaseService)),
        ChangeNotifierProvider(create: (_) => FriendsProvider(supabaseService)),
        ChangeNotifierProvider(create: (_) => ChatProvider(supabaseService, translationService)),
      ],
      child: const MessengerApp(),
    ),
  );
  ```

#### `lib/app.dart`
Contains `MessengerApp`, a `StatelessWidget` that builds the `MaterialApp`:
- Subscribes to `ThemeProvider` to toggle between **Light Theme** and **Dark Theme** on the fly.
- Configures title, debug banners, global routes, and sets `SplashScreen` as the initial destination (`home`).

---

### Core Infrastructure (`lib/core/`)

#### `lib/core/constants.dart`
Holds system-wide configuration, constraints, and supported languages:
- **`AppConstants.supportedLanguages`**: A structured map of language codes (`en`, `es`, `ur`, `fr`, `de`, `zh`, `ar`, `hi`, `ja`, etc.) paired with their English names, native script names, and flag emojis.
- **Constraints**: Maximum voice recording duration (`60` seconds), maximum audio file size (`1048576` bytes / 1 MB).
- **Environment Fallbacks**: Safe defaults for `supabaseUrl`, `supabaseAnonKey`, and `backendUrl`.

#### `lib/core/theme.dart`
Defines the Material 3 visual identity:
- **`AppTheme.lightTheme` & `AppTheme.darkTheme`**:
  - Consistent color palette: Primary Teal (`#00A884`), Secondary Indigo (`#5E5CE6`), Slate backgrounds, card surfaces, and error colors.
  - Custom styling for `AppBarTheme`, `ElevatedButtonThemeData`, `InputDecorationTheme` (rounded pill inputs), and `CardTheme`.

---

### Data Models (`lib/models/`)

All models are written in pure Dart with immutable properties, clean constructor initializers, and JSON serializer/deserializer factory methods (`fromJson` and `toJson`).

#### `lib/models/profile.dart`
Represents a user account in the `profiles` table:
- **Fields**: `id` (UUID), `username`, `email`, `preferredLanguage` (e.g., `'es'`), `avatarUrl`, `isOnline`, `lastSeen`.
- **Purpose**: Tracks identity and the user's default language target for incoming translations.

#### `lib/models/friendship.dart`
Represents relationships between two users:
- **Fields**: `id`, `userId1`, `userId2`, `status` (`'pending'`, `'accepted'`, `'blocked'`), `createdAt`.
- **Helper methods**: `isAccepted`, `isPending`, and helper getters to identify friend IDs regardless of who initiated the request.

#### `lib/models/message.dart`
Represents a single chat entry:
- **Fields**: `id`, `senderId`, `receiverId`, `contentType` (`'text'` or `'voice'`), `content` (text body), `mediaUrl` (URL to audio in Supabase Storage), `mediaDuration` (seconds), `createdAt`, `status` (`'sending'`, `'sent'`, `'delivered'`, `'read'`).

#### `lib/models/translation.dart`
Represents cached translation records:
- **Fields**: `id`, `messageId`, `targetLanguage`, `translatedText`, `detectedLanguage`, `provider` (`'groq'` or `'gemini'`), `createdAt`.

---

### Services Layer (`lib/services/`)

The services layer is the **I/O boundary**. It contains zero UI code and zero `notifyListeners()`. It simply talks to external APIs, databases, hardware, and returns raw data or throws typed exceptions.

#### `lib/services/supabase_service.dart`
Encapsulates all Supabase client operations:
- **Authentication**: `signUp()`, `signIn()`, `signOut()`, `getCurrentUser()`.
- **Profiles**: `getProfile()`, `updateProfile()`, `searchUsers()`.
- **Friendships**: `sendFriendRequest()`, `acceptFriendRequest()`, `declineFriendRequest()`, `getFriends()`.
- **Messages & Realtime**:
  - `fetchMessages(otherUserId)`: Retrieves historical conversation.
  - `sendMessage(message)`: Inserts a new row into `messages`.
  - `subscribeToMessages(onNewMessage, onMessageUpdated)`: Connects to Supabase WebSocket Realtime channel listening to `postgres_changes` on the `messages` table for instant synchronization.
- **Storage**:
  - `uploadVoiceNote(File audioFile)`: Uploads raw audio bytes to the Supabase Storage bucket and returns the public download URL.

#### `lib/services/translation_service.dart`
Connects Flutter to the FastAPI backend:
- Reads the current user's session JWT (`supabase.auth.currentSession?.accessToken`).
- **`translateText(messageId, text, targetLang)`**:
  Sends `POST /translate/text` with JSON body `{"message_id": "...", "text": "...", "target_language": "..."}`. Returns `TranslationResult`.
- **`translateVoice(messageId, audioUrl, targetLang)`**:
  Sends `POST /translate/voice` with JSON body `{"message_id": "...", "audio_url": "...", "target_language": "..."}`. Returns `TranslationResult`.
- **Fault-Tolerant Fallback**: If network fails or backend times out, it gracefully catches exceptions and returns the original text without crashing the app.

#### `lib/services/audio_service.dart`
Handles microphone hardware and audio playback:
- **`record` Package**: Checks microphone permissions, starts recording directly to high-efficiency `.m4a` format, monitors recording duration, and stops recording when hitting the 60-second limit.
- **`audioplayers` Package**: Controls playback (`play`, `pause`, `seek`, `stop`), tracks current playback position, and streams duration events for UI sliders.

---

### State Management: Providers (`lib/providers/`)

Providers extend `ChangeNotifier`. They hold the application state, call services, mutate variables, and call `notifyListeners()` so that observing widgets re-render automatically.

#### `lib/providers/auth_provider.dart`
- **State**: `Profile? currentUserProfile`, `bool isLoading`, `String? errorMessage`.
- **Responsibilities**:
  - Automatically restores user session on app launch.
  - Manages Sign In and Sign Up validation.
  - Updates preferred language in database and local cache.
  - Signs out and clears cached data.

#### `lib/providers/chat_provider.dart`
The largest provider in the app:
- **State**:
  - `List<Message> activeMessages`: Current conversation message list.
  - `Map<String, Translation> translationsCache`: Keyed by `messageId_targetLang`.
  - `bool isRecordingVoice`, `int recordingDuration`.
  - `String? activeAudioMessageId`, `bool isAudioPlaying`, `Duration audioPosition`.
- **Key Methods**:
  - `loadChat(otherUserId)`: Fetches chat history and sets up Realtime WebSocket subscriptions.
  - `sendTextMessage(receiverId, text)`: Optimistically adds message to UI with status `'sending'`, writes to Supabase, updates status to `'sent'`.
  - `sendVoiceNote(receiverId, audioPath, duration)`: Uploads audio file, stores URL, inserts message row.
  - `requestTranslation(message, targetLanguage)`: Checks local cache -> checks DB -> requests from FastAPI -> updates cache and calls `notifyListeners()`.

#### `lib/providers/friends_provider.dart`
- **State**: `List<Profile> friends`, `List<Friendship> pendingRequests`, `List<Profile> searchResults`.
- **Responsibilities**: Loads friends list, accepts/rejects requests, searches users by username/email.

#### `lib/providers/theme_provider.dart`
- **State**: `ThemeMode themeMode` (Light, Dark, or System).
- **Responsibilities**: Toggles theme and persists preference in `SharedPreferences`.

---

### User Interface: Screens (`lib/screens/`)

Screens are top-level views managed by the Navigator.

| Screen | Description |
|---|---|
| `splash_screen.dart` | Initial launch route. Checks if an active Supabase session exists. If yes and onboarded -> navigates to `HomeScreen`; if not onboarded -> `OnboardingScreen`; if no session -> `LoginScreen`. |
| `login_screen.dart` | Email/password sign-in form with loading spinners and error snackbars. |
| `signup_screen.dart` | Registration form (username, email, password) with password confirmation. |
| `onboarding_screen.dart` | First-time user setup allowing the user to pick their native/preferred language with visual flag cards. |
| `home_screen.dart` | Main dashboard displaying active chat threads, unread badges, last message previews, and tabs for Friends. |
| `chat_screen.dart` | The main interactive screen: AppBar with receiver avatar & status, scrollable ListView of messages, and `ChatInputBar`. |
| `friends_screen.dart` | Manages friends: Active Friends tab, Pending Requests tab with Accept/Decline actions. |
| `search_screen.dart` | Instant user search to find other registered users and send friend requests. |
| `profile_screen.dart` | Account settings: change avatar, update preferred translation language, switch dark mode, and log out. |

---

### Reusable UI Components (`lib/widgets/`)

#### `lib/widgets/message_bubble.dart`
Renders an individual text message:
- Distinguishes outgoing messages (aligned right, primary teal bubble) from incoming messages (aligned left, slate/card bubble).
- Displays the original text.
- If a translation exists or is fetched, displays a clean translation section below with a language tag (e.g. `Translated to Spanish`).
- Tapping the bubble toggles between translated and original view.

#### `lib/widgets/voice_message_bubble.dart`
Renders a custom voice note player:
- Play/Pause icon button.
- Scrubbable progress slider showing current position vs total audio duration.
- Collapsible text panel underneath showing the **AI-generated transcript and translation** generated by Gemini.

#### `lib/widgets/chat_input_bar.dart`
The interactive bottom input area:
- Text input field with multi-line auto-expand.
- Send button (visible when text is entered).
- Microphone button with hold-to-record or tap-to-lock voice recording.
- Visual recording timer counter (e.g., `0:24 / 1:00`) with cancel swipe.

#### `lib/widgets/notification_banner.dart`
An in-app floating banner that alerts the user when a new message arrives from a friend while they are browsing another screen.

---

## 5. Backend Microservice Deep Dive (`backend/`)

The backend is built with **FastAPI** (Python 3.12) and deployed serverlessly on Vercel.

### 1. `backend/main.py`
The FastAPI application:
- Configures CORS middleware allowing requests from mobile origins.
- Declares endpoints:
  - `GET /health`: Health-check endpoint returning `{"status": "ok"}`.
  - `POST /translate/text`: Accepts text translation requests.
  - `POST /translate/voice`: Accepts voice translation requests.

### 2. `backend/auth.py`
Security gatekeeper:
- Reads the HTTP `Authorization: Bearer <JWT>` header.
- Decodes and cryptographically verifies the token against the Supabase JWT Secret.
- Extracts the authenticated `user_id`. Rejects unauthenticated requests with HTTP `401 Unauthorized`.

### 3. `backend/rate_limit.py`
Protects AI API quotas:
- Tracks API request timestamps per `user_id` using an in-memory sliding window.
- Limits each user to a safe quota (e.g., 30 translations per minute). Rejects abusive callers with HTTP `429 Too Many Requests`.

### 4. `backend/translate_text.py`
Groq AI integration:
- Uses Groq SDK with model **`openai/gpt-oss-120b`** (or `llama-3.3-70b-versatile`).
- Sends a structured system prompt instructing the model to detect the source language and return accurate translations preserving tone and colloquial meaning in strict JSON format.

### 5. `backend/translate_voice.py`
Google Gemini integration:
- Uses Google GenAI SDK with model **`gemini-3.1-flash-lite`**.
- Downloads the `.m4a` audio file from Supabase Storage into memory.
- Performs **Transcription + Language Detection + Target Translation in a single inference call**, saving bandwidth, latency, and token cost.

### 6. `backend/supabase_client.py`
Uses the Supabase Admin Service Role key to insert completed translation records into the PostgreSQL `translations` table so future requests are served from cache.

---

## 6. Database & Security Architecture (`supabase_schema.sql`)

### PostgreSQL Schema
```sql
-- 1. PROFILES TABLE
CREATE TABLE profiles (
  id UUID REFERENCES auth.users ON DELETE CASCADE PRIMARY KEY,
  username TEXT UNIQUE NOT NULL,
  email TEXT NOT NULL,
  preferred_language TEXT DEFAULT 'en' NOT NULL,
  avatar_url TEXT,
  is_online BOOLEAN DEFAULT false,
  last_seen TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 2. FRIENDSHIPS TABLE
CREATE TABLE friendships (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id_1 UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  user_id_2 UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  status TEXT CHECK (status IN ('pending', 'accepted', 'blocked')) DEFAULT 'pending' NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  UNIQUE(user_id_1, user_id_2)
);

-- 3. MESSAGES TABLE
CREATE TABLE messages (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  sender_id UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  receiver_id UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  content_type TEXT CHECK (content_type IN ('text', 'voice')) DEFAULT 'text' NOT NULL,
  content TEXT,
  media_url TEXT,
  media_duration INTEGER,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 4. TRANSLATIONS TABLE (Cache)
CREATE TABLE translations (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  message_id UUID REFERENCES messages(id) ON DELETE CASCADE NOT NULL,
  target_language TEXT NOT NULL,
  translated_text TEXT NOT NULL,
  detected_language TEXT,
  provider TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  UNIQUE(message_id, target_language)
);
```

### Row Level Security (RLS)
Supabase enforces privacy at the PostgreSQL engine level:
- **`messages` Policy**: A user can only `SELECT` messages where `auth.uid() = sender_id OR auth.uid() = receiver_id`.
- **`messages` Insert Policy**: A user can only `INSERT` a message where `auth.uid() = sender_id`.
- **`friendships` Policy**: Users can only inspect friendship rows where their UUID is either `user_id_1` or `user_id_2`.

---

## 7. Essential Flutter & Dart Concepts (Student Cheat Sheet)

### 1. `ChangeNotifier` & `notifyListeners()`
- **Concept**: A simple class that maintains a list of listeners.
- **Usage**: When state variables change (e.g., new message added to a list), call `notifyListeners()`. Flutter automatically schedules rebuilds for any widget watching that provider.
```dart
class ChatProvider extends ChangeNotifier {
  List<Message> messages = [];

  void addMessage(Message msg) {
    messages.add(msg);
    notifyListeners(); // <-- Triggers UI rebuild
  }
}
```

### 2. `context.watch<T>()` vs `context.read<T>()`
- **`context.watch<T>()`**: Listens to changes. When `notifyListeners()` is called, the widget enclosing this call will rebuild. Used inside `build()` methods.
- **`context.read<T>()`**: Reads the provider once without subscribing to updates. Used inside callbacks like `onPressed` or `onTap`.

### 3. Factory Constructors (`fromJson`)
- In Dart, a `factory` constructor can return an instance of a class after parsing raw data:
```dart
factory Message.fromJson(Map<String, dynamic> json) {
  return Message(
    id: json['id'],
    content: json['content'],
    createdAt: DateTime.parse(json['created_at']),
  );
}
```

### 4. Asynchronous Programming (`Future` vs `Stream`)
- **`Future`**: Represents a single value or error available in the future (e.g., HTTP request). Handled using `async / await`.
- **`Stream`**: A sequence of asynchronous events emitted over time (e.g., Supabase Realtime WebSocket events). Handled using `.listen()` or `StreamBuilder`.

---

## 8. Build & Deployment Workflows

### Running Locally
```powershell
# 1. Run Flutter with environment flags
flutter run `
  --dart-define=SUPABASE_URL="https://your-project.supabase.co" `
  --dart-define=SUPABASE_ANON_KEY="your-anon-key" `
  --dart-define=BACKEND_URL="http://127.0.0.1:8000"

# 2. Run FastAPI backend
cd backend
uvicorn main:app --reload --port 8000
```

### GitHub Actions CI/CD (`.github/workflows/build_apk.yml`)
To build a production release APK without needing local Android SDKs:
1. Push code to `master`.
2. Navigate to **Actions** -> **Build Android APK** -> **Run workflow**.
3. The workflow installs Java 17, sets up Flutter, injects GitHub Secrets (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `BACKEND_URL`) via `--dart-define`, runs `flutter build apk --release`, and uploads the signed artifact.

---
*Created for AI Multilingual Messenger.*
