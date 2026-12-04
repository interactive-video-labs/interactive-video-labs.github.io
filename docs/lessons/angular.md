# Angular sample lesson

This example uses the standalone `InteractiveVideoComponent` from the Angular
wrapper. The lesson video pauses at one cue and offers two branch clips.

## Install

In an existing Angular app:

```sh
npm install @interactive-video-labs/angular @interactive-video-labs/core
```

## Add the lesson component

```typescript
import { Component } from '@angular/core';
import {
  InteractiveVideoComponent,
  type CuePoint,
} from '@interactive-video-labs/angular';

@Component({
  selector: 'app-interactive-lesson',
  standalone: true,
  imports: [InteractiveVideoComponent],
  template: `
    <iv-interactive-video
      [videoUrl]="videoUrl"
      [cues]="cues"
    ></iv-interactive-video>
  `,
})
export class InteractiveLessonComponent {
  readonly videoUrl =
    'https://interactive-video-labs.github.io/assets/sample-video.mp4';

  readonly cues: CuePoint[] = [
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
}
```

This uses Angular's standalone component imports. For event outputs,
decision adapters, and live-session inputs, see the
[Angular wrapper README](https://github.com/interactive-video-labs/interactive-video-angular-wrapper#readme).

Return to the [sample lessons](../index.html#sample-lessons).
