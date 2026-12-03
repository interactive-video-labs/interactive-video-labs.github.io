# Player events and analytics

The core player exposes lifecycle and interaction events so an application can
observe what is happening during a lesson. The organization overview lists
these event names:

| Event | When it is useful |
| --- | --- |
| `PLAYER_LOADED` | The player has initialized. |
| `VIDEO_STARTED` | Playback begins. |
| `VIDEO_PAUSED` | Playback pauses. |
| `VIDEO_ENDED` | The lesson video ends. |
| `CUE_TRIGGERED` | A configured cue is reached. |
| `INTERACTION_COMPLETED` | The viewer completes an interaction. |
| `ERROR` | The player reports an error. |

Use the event hooks documented by the
[core SDK](https://github.com/interactive-video-labs/interactive-video-core#readme)
to connect player activity to your application's telemetry. Check the current
API reference for the event payloads and subscription methods; avoid depending
on undocumented payload fields.

## What to measure

Start with questions that help improve the lesson: whether viewers reach a
checkpoint, which branches are selected, where playback stops, and whether
player errors occur. Keep the measurements proportional to those questions.

Player events and learner decisions serve different purposes. Events describe
playback or interaction lifecycle; a decision adapter records viewer responses.
Do not treat an event log as a substitute for the persistence behavior your
application needs.

## Privacy and consent

- Tell viewers what activity is collected and why.
- Avoid sending free-text answers, personal data, or credentials to analytics
  unless your product has a clear lawful basis and appropriate safeguards.
- Limit retention and access according to your organization's data policy.
- Handle telemetry failures separately from video playback so analytics
  outages do not silently become lesson failures.

For stored responses, see [decision persistence](decision-persistence.html).
Return to the [documentation home](index.html).
