# Svelte sample lesson

This Svelte example uses the `InteractiveVideo` action from the Svelte wrapper.
The action mounts the player on the element that carries the `use:` directive.

## Install

In an existing Svelte app:

```sh
npm install @interactive-video-labs/svelte @interactive-video-labs/core svelte
```

## Add the lesson component

```svelte
<script lang="ts">
  import InteractiveVideo, {
    type InteractiveVideoProps,
  } from '@interactive-video-labs/svelte';
  import '@interactive-video-labs/core/dist/style.css';

  const playerOptions: InteractiveVideoProps = {
    videoUrl:
      'https://interactive-video-labs.github.io/assets/sample-video.mp4',
    cues: [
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
    ],
    onAnalyticsEvent: (event, payload) => {
      console.info('Interactive lesson:', event, payload);
    },
  };
</script>

<div use:InteractiveVideo={playerOptions}></div>
```

`onAnalyticsEvent` is optional. The wrapper also supports event listeners on
the action element and an `onPlayerReady` callback; see the
[Svelte wrapper README](https://github.com/interactive-video-labs/interactive-video-svelte-wrapper#readme)
for details.

Return to the [sample lessons](../index.html#sample-lessons).
