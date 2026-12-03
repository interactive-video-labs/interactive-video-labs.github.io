# Cues and interactions

A cue associates a point in the lesson timeline with a payload. When the player
reaches a cue, the payload can describe an interaction to show the viewer.
Application code supplies the cue configuration to the core player.

## Cue shape

A cue commonly includes a stable `id`, a `time` in seconds, a human-readable
`label`, and a `payload`. For example:

```typescript
const cues = [
  {
    id: 'check-understanding',
    time: 12,
    label: 'Check understanding',
    payload: {
      interaction: {
        type: 'choice',
        title: 'Quick question',
        question: 'Which option best describes the topic?',
        options: ['Option A', 'Option B'],
      },
    },
  },
];
```

Refer to the [core SDK README](https://github.com/interactive-video-labs/interactive-video-core#readme)
for the supported types and exact payload options.

## Interaction patterns

- **Choice or quiz:** Present answer options. The core README demonstrates a
  `choice` interaction with a `correctAnswer`.
- **Text response:** Ask the viewer for a text answer with the `text`
  interaction type.
- **Video branch:** Use `choice-video-segment-change` when choices should point
  to video URLs. Its options use a `level` and a `video` URL.
- **Custom payload:** A cue can carry application-defined data when no built-in
  interaction is needed.

## Branch example

The following illustrates the documented branching payload shape. Replace the
URLs with clips available to your application:

```typescript
{
  id: 'choose-a-path',
  time: 20,
  label: 'Choose a path',
  payload: {
    interaction: {
      type: 'choice-video-segment-change',
      title: 'Choose your path',
      question: 'Which walkthrough would you like?',
      options: [
        { level: 'Introduction', video: '/media/intro.mp4' },
        { level: 'Advanced', video: '/media/advanced.mp4' },
      ],
    },
  },
}
```

## Authoring tips

- Place a cue where the viewer has enough context to make a decision.
- Make each option's outcome clear before the viewer chooses.
- Use stable cue IDs so decisions and logs are easier to interpret.
- Test cue timing with the actual encoded video; editing or replacing media can
  shift the intended moment.
- The core also supports subtitle-based cue generation; consult its current
  README for implementation details.

Continue with [decision persistence](decision-persistence.html) or return to
the [documentation home](index.html).
