# Explore the sample videos

The homepage includes three MP4 files so you can preview the media used in a
branching lesson. The clips are individual assets; the homepage's native video
controls let you play them, but the page does not itself run an interactive
lesson. Cues and branch transitions are configured with the core SDK.

| File | Role in the example |
| --- | --- |
| [`sample-video.mp4`](../assets/sample-video.mp4) | Main lesson video. |
| [`sample-interaction-1.mp4`](../assets/sample-interaction-1.mp4) | Example clip for one interaction path. |
| [`sample-interaction-2.mp4`](../assets/sample-interaction-2.mp4) | Example clip for another interaction path. |

## Preview them

Open the [homepage](../) and use the controls on each video card. For a local
preview, run a web server from the repository root:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`. Serving the site over HTTP keeps the video
URLs relative to the page and avoids `file://` browser restrictions.

## Use them in a player

The core SDK's cue configuration can refer to video URLs for branch options.
When using these files in your own lesson, point to their deployed URLs or
serve copies from your application. Configure the cue and interaction in the
player; having the clips available by URL alone does not create a branch.

See the [quick start](quick-start.html) and the
[core SDK example](https://github.com/interactive-video-labs/interactive-video-core/tree/main/examples)
for a working player setup.

## Adding or replacing media

- Keep filenames and paths in sync with any references in the homepage and
  lesson configuration.
- Check that the encoded video plays in a modern browser and includes captions
  when the spoken content needs them.
- Avoid autoplaying sound; let viewers start and control playback.

Return to the [documentation home](index.html).
