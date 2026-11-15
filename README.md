# CSS Column Animation Gallery

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/css-column-animation/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A complete runnable reconstruction of the 19.27-second screen recording.

## Six animations visible in the video

1. **Smooth Equalizer** — five cyan columns animate their heights in staggered sequence.
2. **Wave Columns** — five purple columns move vertically with staggered timing.
3. **Growing Columns** — yellow/orange columns grow in height.
4. **Pulse Columns** — red/pink columns pulse their opacity.
5. **Bounce Columns** — green columns bounce upward.
6. **Rotate Columns** — pink columns rotate around their bottom edge.

## CSS snippets transcribed from the screen

### Smooth Equalizer
```css
@keyframes equalizer {
  0%, 100% { height: 60px; }
  50% { height: 120px; }
}
```

### Wave Columns
```css
@keyframes wave {
  50% {
    transform: translateY(-18px);
  }
}
```

### Growing Columns
```css
@keyframes grow {
  50% {
    height: 250px;
  }
}
```

### Pulse Columns
```css
@keyframes pulse {
  50% {
    opacity: 1;
  }
}
```

### Bounce Columns
```css
@keyframes bounce {
  30% {
    transform: translateY(-25px);
  }
}
```

### Rotate Columns
```css
@keyframes rotate {
  50% {
    transform: rotate(10deg);
  }
}
```

## Run locally

No dependencies or build step are required.

```bash
python -m http.server 8000
```

Open http://localhost:8000

## Project structure

```text
css-column-animation/
├── index.html
├── style.css
└── README.md
```

## Accuracy note

The six animation names, colours, visible keyframe declarations and design were read from the screen recording. The full HTML/CSS layout, responsive styles, stagger delays and implementation details are reconstructed as a working project, not claimed to be the original creator's verbatim source.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
