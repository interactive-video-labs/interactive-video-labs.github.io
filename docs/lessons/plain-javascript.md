# Plain JavaScript sample lesson

This example uses the core player directly, with no framework wrapper. It
starts a lesson video and offers two video branches at a cue.

## Install

In an existing JavaScript project with npm package resolution:

```sh
npm install @interactive-video-labs/core
```

Add a player container to the page:

```html
<div id="lesson-player"></div>
```

## Configure the lesson

```javascript
import {
  IVLabsPlayer,
  InMemoryDecisionAdapter,
} from '@interactive-video-labs/core';

const videoUrl =
  'https://interactive-video-labs.github.io/assets/sample-video.mp4';

const cues = [
  {
    id: 'choose-a-path',
    time: 5,
    label: 'Choose a path',
    payload: {
      interaction: {
        type: 'choice-video-segment-change',
        title: 'Choose your path',
        description: 'Pick the example you want to explore.',
        question: 'Which walkthrough would you like?',
        options: [
          {
            level: 'Example one',
            video:
              'https://interactive-video-labs.github.io/assets/sample-interaction-1.mp4',
          },
          {
            level: 'Example two',
            video:
              'https://interactive-video-labs.github.io/assets/sample-interaction-2.mp4',
          },
        ],
      },
    },
  },
];

const player = new IVLabsPlayer('lesson-player', {
  videoUrl,
  cues,
  decisionAdapter: new InMemoryDecisionAdapter(),
});

player.init();
```

The in-memory adapter keeps decisions for the current page session. See the
[decision persistence guide](../decision-persistence.html) to choose a
different adapter.

The package import above expects your JavaScript project to resolve npm
packages. For a no-build HTML example, see the core repository's
[plain HTML example](https://github.com/interactive-video-labs/interactive-video-core/tree/main/examples).

Return to the [sample lessons](../index.html#sample-lessons).
