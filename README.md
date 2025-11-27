# Inner Corners CSS

CSS library for creating concave (inset) corners between adjacent blocks.

## What is it for?

When two blocks with rounded corners are placed next to each other, an empty space forms between them. Inner corner fills this space, creating a smooth transition.

```
┌──────────┐
│  Block   │▓ ← inner corner
└──────────┼──────────┐
           │  Block   │
           └──────────┘
```

## Installation

```html
<link rel="stylesheet" href="inner-corners.css" />
```

## How it works

The library uses `mask-composite: exclude` to cut out a quarter-circle from the element. Each class defines which corner is cut:

| Class      | Cuts corner  |
| ---------- | ------------ |
| `inset-tl` | Top-left     |
| `inset-tr` | Top-right    |
| `inset-bl` | Bottom-left  |
| `inset-br` | Bottom-right |

## Usage

### Structure

```html
<div
  class="inset-corner inset-tl"
  style="
    position: absolute;
    bottom: 0;
    right: -24px;
    width: 24px;
    height: 24px;
    background: #your-color;
    rotate: 90deg;
  "
></div>
```

### Required inline styles

| Property                    | Description                             |
| --------------------------- | --------------------------------------- |
| `position: absolute`        | Position relative to parent             |
| `width` / `height`          | Size = corner radius                    |
| `background`                | Color = adjacent block or page bg color |
| `top/bottom` + `left/right` | Corner position                         |
| `rotate`                    | Rotation angle (90deg or 270deg)        |

### CSS variable `--r`

Default cut radius is `24px`. You can change it:

```html
<div
  class="inset-corner inset-tl"
  style="--r: 16px; width: 16px; height: 16px; rotate: 90deg; ..."
></div>
```

## Examples

### L-shape

```html
<!-- Top block -->
<div
  style="position: relative; background: #c8ff00; width: 160px; height: 160px; border-radius: 24px 24px 0 0;"
>
  <!-- Inner corner: right: -X → rotate: 90deg -->
  <div
    class="inset-corner inset-tl"
    style="
      position: absolute;
      bottom: 0;
      right: -24px;
      width: 24px;
      height: 24px;
      background: #c8ff00;
      rotate: 90deg;
    "
  ></div>
</div>

<!-- Bottom block -->
<div
  style="background: #c8ff00; width: 280px; height: 80px; border-radius: 0 24px 24px 24px;"
></div>
```

## Rotation guide

| Position    | Rotate   |
| ----------- | -------- |
| `right: -X` | `90deg`  |
| `left: -X`  | `270deg` |

## Browser support

Uses CSS mask and mask-composite:

- Chrome 120+
- Firefox 53+
- Safari 15.4+
- Edge 120+

## License

MIT
