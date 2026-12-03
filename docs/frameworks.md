# Choose a framework integration

The core player is framework-agnostic: it can be used directly in a JavaScript
application. If you prefer framework-specific components, Interactive Video
Labs publishes wrappers that build on the core package.

| Framework | Package | Repository |
| --- | --- | --- |
| React | `@interactive-video-labs/react` | [React wrapper](https://github.com/interactive-video-labs/interactive-video-react-wrapper) |
| Vue 3 | `@interactive-video-labs/vue` | [Vue wrapper](https://github.com/interactive-video-labs/interactive-video-vue-wrapper) |
| Angular | `@interactive-video-labs/angular` | [Angular wrapper](https://github.com/interactive-video-labs/interactive-video-angular-wrapper) |
| Svelte | `@interactive-video-labs/svelte` | [Svelte wrapper](https://github.com/interactive-video-labs/interactive-video-svelte-wrapper) |

Each wrapper depends on the core package. For example, the React packages can
be installed together:

```sh
pnpm add @interactive-video-labs/react @interactive-video-labs/core
```

For Vue, Angular, or Svelte, replace the wrapper package with the corresponding
package from the table.

## Which should I use?

- Use the **core SDK** when you want direct control, use plain JavaScript, or
  have a framework without a dedicated wrapper.
- Use a **framework wrapper** when you want to integrate player setup with your
  framework's component and lifecycle patterns.
- Keep cue configuration and lesson data independent from presentation where
  practical, so the same lesson can be reused by different clients.

Wrapper APIs can evolve independently. Follow the setup instructions in the
specific wrapper repository and check its compatibility requirements before
upgrading.

See the [quick start](quick-start.html) for the core, or browse all
[organization repositories](https://github.com/interactive-video-labs?tab=repositories).
