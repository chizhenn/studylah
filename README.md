# StudyLah

An Android peer-learning app for university students (SDG 4: Quality Education). It connects students with tutors and combines mentoring, self-study tools, a book marketplace and learning events in one app.

Mobile Application Development group project.

**Tech stack:** Java, Android Studio (min SDK 24), Oracle APEX REST API (database), Volley, Retrofit, Glide, Google Maps SDK

![Screenshots](screenshots.png)

## Features
| Module | Features |
|---|---|
| Accounts | Student and tutor registration, login with hashed passwords, email OTP verification, forgot password, profile editing |
| Mentoring | Subject preference matching, tutor suggestions and search, scheduling via Google Calendar booking links |
| Self-learning | Flashcard decks, to-do list with categories and priorities, Pomodoro timer |
| Marketplace | Buy and sell reference books and past-year papers, with item upload and a map location |
| Events | Tutors create learning events; students browse, join and give feedback |

## Code
- `app/src/main/java/com/example/studylah/`: all Java source (activities, adapters, API calls)
- `app/src/main/res/values/`: strings, colours, themes
- `ApiConfig.java`: set your Oracle APEX REST base URL
- `strings.xml`: set your Google Maps key (`google_maps_key`)

Layouts and image assets are not included to keep the repo small.
