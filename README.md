# ShortGameBuddy

An Android app for practising golf's short game and putting with scored drills, so practice sessions turn into numbers you can track over time.

Built by hand in Java in 2018, before AI coding tools, as a side project with a golfing friend.

## What it does

- **Short game drills (9).** Short and long chips, rough chip, short, medium and long pitches, lob shot, and short and long bunker shots. You hit a set of balls per drill and enter where each one finished.
- **Putting drills (6).** Short 3 ft and 6 ft putts, makeable putts, medium putts, lag putts and big-breaking putts.
- **Scorecards.** Each session becomes a card with a total score, a grade and a handicap-equivalent rating, so you can see what level your short game is playing at.
- **History.** Saved short-game and putting cards in swipeable lists to track progress.

## Tech

| | |
|---|---|
| Language | Java |
| Platform | Android SDK, Gradle |
| Storage | SQLite (contract and helper classes) |
| UI | Activities per drill, list adapters, swipe gestures |

The project also carries a product backlog (`app/src/main/java/Backlog Ideas`): practice schedules, notes, achievements, stat sharing and new drills.

## Build

Open the folder in Android Studio and run the `app` configuration, or:

```sh
./gradlew assembleDebug
```
