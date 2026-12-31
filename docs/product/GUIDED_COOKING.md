# Guided Cooking: "Cook with Me"

**Status:** Planned, not implemented. Requires an unlocked recipe.

## 1. Screen

One step at a time, with:

- Photograph and expected visual result.
- Ingredients for this step, scaled to the chosen servings.
- Temperature and heat intensity.
- Timers.
- Common mistakes.
- Previous and next buttons, and access to all steps.
- Cheferino and Cheferina, with help for the current step ([AI_ASSISTANT.md](../AI_ASSISTANT.md)).

Main controls are at least 64 x 64 CSS pixels **(proposed)**, for use with wet hands. Voice controls are a future feature, so every action has a named command in the code.

## 2. Session

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : start with servings
    ACTIVE --> PAUSED : pause
    PAUSED --> ACTIVE : resume
    ACTIVE --> COMPLETED : last step confirmed
    ACTIVE --> INTERRUPTED : no activity for 24 hours
    PAUSED --> INTERRUPTED : no activity for 24 hours
    INTERRUPTED --> ACTIVE : resume within 7 days
    INTERRUPTED --> [*] : expired
    COMPLETED --> [*]
```

- The session pins the recipe version, servings, and personal adjustments.
- The current step is saved on the device immediately and on the server when online. The most recent change wins.
- A user has one active session per recipe and up to 3 in total **(proposed)**, because several dishes can be cooked together.
- Completion offers "Mark as cooked", but does not record it automatically.

## 3. Timers

A timer stores **when it ends**, not how many seconds are left. It is correct after a restart without running in the background.

| State | Stored data |
|---|---|
| Running | `endsAt` |
| Paused | `remainingSeconds` |
| Finished | `endedAt` |

- Several timers run together, each with a name and its step.
- Pausing the session does **not** pause the timers: food on the stove keeps cooking. The app says so and offers to pause each timer.
- Moving to another step does not stop a timer.

## 4. Interruptions

| Situation | Behavior |
|---|---|
| App in background | The timer continues; a local notification is scheduled when it starts |
| App closed | On reopening, the app restores the step and recalculates every timer |
| Timer ended while away | Shows "Ended 4 minutes ago" and advice on checking the food. It never assumes that the food is ready or safe |
| Device restarted | Timers are recalculated. Notifications are scheduled again when the app opens |
| Clock changed | The app compares with server time when online and warns if the difference is large |
| Two devices | The latest change wins. Timers ring on the device that started them |

### Platform limits

| Capability | Android | Web |
|---|---|---|
| Timer notification with the app closed | Local notification; exact timing can depend on permission and battery settings | Not reliable with the page closed. The app says so before starting |
| Screen wake lock | Supported | Depends on the browser; released when the page is hidden |
| Sound | Notification channel | Needs a previous user interaction |

Wake lock is optional and off by default **(proposed)**. The app never presents a timer as a safety device.

## 5. Offline Behavior

When a session starts, the device keeps the text and images of that recipe until the session ends. Steps and timers then work without a connection, and progress is synchronized later. Starting a new session, generative AI, and other recipes need a connection. This cache is not the offline recipe book.
