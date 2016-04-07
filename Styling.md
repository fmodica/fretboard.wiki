The majority of the fretboard's HTML elements (which represent strings, frets, notes, etc.) are absolutely positioned and animated in JavaScript. This means that you can't really change WHERE elements are. But you have control over how the elements look.

The fretboard itself has a CSS class of "fretboard-body" and you can set things like its background (maybe use a cool image!), border, box-shadow etc.

```
.fretboard-container .fretboard-body {
    background: wheat;
    border: 1px solid gray;
}
```

You can also change how most of the other fretboard elements look directly with CSS.

See the index.html for an example of 2 fretboards. One is using the default CSS, and another (commented out) has an astronomy theme (why would I do this? I don't know. I majored in astronomy. Whatever...)

Note that in the future I may provide other fretboard renderers (e.g. an SVG renderer). You can also write one yourself (details to come).