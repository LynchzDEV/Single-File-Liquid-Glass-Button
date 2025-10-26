# Liquid Glass

Okay so basically this is a glass morphism effect that actually looks good (no cap).

https://github.com/user-attachments/assets/34b2c679-2ff6-48e4-a2c4-a24460c3ccac

## What is this?

You know those fancy glass effects you see on modern UIs? Yeah, this is that but with some extra sauce. It's a liquid glass effect that uses SVG filters to create chromatic aberration and displacement effects. Think of it like looking through warped glass that splits light into RGB channels.

## Features

- **Multiple variants** - subtle, default, bold, and ghost modes
- **Upload your own backgrounds** - images or videos, whatever vibes you're going for
- **Auto dark mode** - reads your system preference like a good citizen
- **Pure vanilla JS** - no framework bloat, just straight up DOM manipulation
- **Responsive** - works on different screen sizes
- **Fallback handling** - even works on browsers that don't support all the fancy stuff

## How to use

Just open `index.html` in your browser. That's it.

Then you can:
- Click the variant buttons to switch between different glass styles
- Upload a background image or video to see how it interacts with different content
- Watch the glass effect warp and distort whatever's behind it

## The variants

- **Subtle** - for when you want glass but don't want to be too extra
- **Default** - good balance, recommended for most use cases
- **Bold** - crank it up, full chromatic aberration vibes
- **Ghost** - barely there, just the outline really

## Tech stuff

Uses a bunch of SVG filters under the hood:
- `feDisplacementMap` for the warping effect
- `feColorMatrix` to split RGB channels
- `feBlend` to combine them back together
- `feGaussianBlur` because blur makes everything better

For browsers that don't support SVG filters, there's a gnarly fallback that uses CSS transforms, filters, and blend modes. It's like 200 lines of pure chaos but it works.

## Browser support

Works best on Chrome/Edge. Safari and Firefox get the fallback styles which are still pretty nice but not quite the same. The fallback code is honestly kind of ridiculous (check out that nested ternary madness) but hey, it gets the job done.

## Performance

Uses `will-change`, `contain`, and `isolation` for better rendering performance. Still gonna be a bit heavy on older devices though because we're doing a lot of visual processing.

## License

Do whatever you want with it idc
