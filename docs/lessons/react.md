# React sample lesson

This React example uses the `InteractiveVideo` component from the React
wrapper. It shares the same branching lesson as the
[plain JavaScript example](plain-javascript.html).

## Install

In an existing React app:

```sh
npm install @interactive-video-labs/react @interactive-video-labs/core react react-dom
```

## Add the lesson component

```jsx
import { InteractiveVideo } from '@interactive-video-labs/react';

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

export function InteractiveLesson() {
  return (
    <InteractiveVideo
      videoUrl={videoUrl}
      cues={cues}
      onAnalyticsEvent={(event, payload) => {
        console.info('Interactive lesson:', event, payload);
      }}
    />
  );
}
```

Render `InteractiveLesson` from your app as you would any other React
component. The callback is optional; use it to connect player events to your
application's analytics according to your privacy policy.

See the [React wrapper README](https://github.com/interactive-video-labs/interactive-video-react-wrapper#readme)
for all supported props and the forwarded player ref.

Return to the [sample lessons](../index.html#sample-lessons).
