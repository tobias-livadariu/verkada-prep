# Mobile refresher: iOS and Android

Spend one short session on the common architecture and lifecycle. Verkada's healthcare setup docs describe an iPad Guest app. Reviewing Android is preparation for mobile development generally. [Guest tablet setup](https://help.verkada.com/guest/healthcare/set-up-a-guest-tablet-for-healthcare)

| Area | iOS | Android |
| --- | --- | --- |
| Language and UI | Swift with SwiftUI, plus UIKit in existing apps | Kotlin with Jetpack Compose, plus Views in existing apps |
| State | View state and observable models, with UI updates on the main actor | Compose state and ViewModel, commonly with Flow for state updates |
| Async work | Swift concurrency with `async/await` and tasks | Kotlin coroutines with coroutine scopes |
| Lifecycle | App or scene foreground and background transitions | Activity and process lifecycle, configuration changes |
| Development | Xcode, Simulator, Instruments | Android Studio, Emulator, Logcat and profiler |

[Apple SwiftUI](https://developer.apple.com/swiftui/) · [Android Compose](https://developer.android.com/compose) · [Android architecture](https://developer.android.com/topic/architecture)

## Kiosk review

A kiosk must tolerate interrupted connectivity and a shared physical screen. A submitted request may succeed after its response is lost, so keep an idempotency key for retries. On resume, refresh the authoritative state. Clear the previous visit's displayed information when returning to the start screen. Bound any local retention of sensitive inputs. Handle camera permission denial and offer a staff assistance path.

Exercise a single screen with states for editing, submitting, pending review, and unable to connect. Run or sketch it for both platforms. Explain how navigating away cancels view-owned tasks and how an already-submitted visit is recovered when the app resumes. [WebSocket reconnect](../backend/websockets/README.md)
