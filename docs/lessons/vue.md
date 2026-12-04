# Vue sample lesson

This Vue 3 example uses the `InteractiveVideo` component from the Vue wrapper.
It presents the same cue and two video branches as the
[plain JavaScript example](plain-javascript.html).

## Install

In an existing Vue 3 app:

```sh
npm install @interactive-video-labs/vue @interactive-video-labs/core vue
```

## Add the lesson component

```vue
<script setup>
import InteractiveVideo from '@interactive-video-labs/vue';
import '@interactive-video-labs/core/dist/style.css';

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

function handleAnalyticsEvent(event, payload) {
  console.info('Interactive lesson:', event, payload);
}
</script>

<template>
  <InteractiveVideo
    :video-url="videoUrl"
    :cues="cues"
    :on-analytics-event="handleAnalyticsEvent"
  />
</template>
```

The analytics callback is optional. The wrapper also supports event listeners,
reactive cue updates, and access to the underlying player; consult the
[Vue wrapper README](https://github.com/interactive-video-labs/interactive-video-vue-wrapper#readme)
for details.

Return to the [sample lessons](../index.html#sample-lessons).
