# Interactive video concepts

Interactive Video Labs adds decision points to a video timeline. A lesson can
pause at a cue, show an interaction, then continue or move to a related clip
based on the viewer's response.

## The building blocks

| Term | Meaning |
| --- | --- |
| Player | Coordinates media playback, cue handling, interactions, and player events. |
| Cue | A point on the lesson timeline with an ID, time, label, and payload. |
| Interaction | A prompt presented to the viewer, such as a choice or text response. |
| Segment | A video clip used as part of a larger lesson or as a branch. |
| Decision adapter | A pluggable mechanism for recording and retrieving viewer decisions. |

## A typical viewing flow

1. The player starts the lesson video.
2. Playback reaches a configured cue.
3. The player pauses and presents the interaction associated with that cue.
4. The viewer responds; the configured adapter can record the decision.
5. The lesson resumes or follows a selected video segment.

Not every cue needs to ask a question. A cue payload can also carry other
application-defined information. The interaction and branching options are
configured by the application that creates the player.

## Player states

The core player coordinates states such as `idle`, `playing`, and
`waitingForInteraction`. Treat the player as the owner of playback and cue
transitions; use its documented API rather than independently changing media
state in response to the same cue.

For the configuration shape and supported interactions, see the
[core SDK README](https://github.com/interactive-video-labs/interactive-video-core#readme)
and [cue and interaction guide](cues-and-interactions.html).

## Related reading

- [Explore the sample videos](sample-videos.html)
- [Choose a framework integration](frameworks.html)
- [Documentation home](index.html)
