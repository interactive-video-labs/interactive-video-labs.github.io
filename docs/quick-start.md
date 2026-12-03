# Quick start with the core SDK

The core package provides a framework-agnostic TypeScript player. This short
guide gets the package into an existing JavaScript application and points to
the maintained example for the complete API.

## 1. Install the package

Use the package manager already used by your project:

```sh
pnpm add @interactive-video-labs/core
```

```sh
npm install @interactive-video-labs/core
```

```sh
yarn add @interactive-video-labs/core
```

## 2. Add a player container

The player needs a DOM element in which to initialize:

```html
<div id="player-container"></div>
```

## 3. Initialize the player

Create the player with a video URL, cues, and a decision adapter:

```typescript
import {
  IVLabsPlayer,
  LocalStorageDecisionAdapter,
} from '@interactive-video-labs/core';

const player = new IVLabsPlayer('player-container', {
  videoUrl: 'https://interactive-video-labs.github.io/assets/sample-video.mp4',
  decisionAdapter: new LocalStorageDecisionAdapter(),
  cues: [
    {
      id: 'welcome',
      time: 2,
      label: 'Welcome',
      payload: { message: 'Welcome to the lesson!' },
    },
  ],
});

player.init();
```

Use a video URL that is reachable by the application hosting the player. The
core SDK README includes a fuller example with choice, text, and video-segment
interactions.

## Next steps

- Read [interactive video concepts](concepts.html) before designing a lesson.
- Learn how to [configure cues and interactions](cues-and-interactions.html).
- Choose an adapter in [decision persistence](decision-persistence.html).
- Explore the [core SDK README and examples](https://github.com/interactive-video-labs/interactive-video-core#readme).

Return to the [documentation home](index.html).
