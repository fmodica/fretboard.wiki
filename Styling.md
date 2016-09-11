The majority of the fretboard's HTML elements (which represent strings, frets, notes, etc.) are absolutely positioned and animated in JavaScript. This means that you can't really change WHERE elements are. But you have control over how the elements look.

The fretboard itself has a CSS class of **fretboard-body** and you can set things like its background (maybe use a cool image!), border, box-shadow etc:

```
.fretboard-container .fretboard-body {
    background: wheat;
    border: 1px solid gray;
}
```

By default the **fretboard-body** element is responsive and grows to meet the height/width of its container (the **fretboard-container** element). So if you want the fretboard height/width to be a pixel or percentage value that never changes, just set that value on your CSS on the **fretboard-container** class: 

```
.fretboard-container {
    width: 100%;
    height: 210px;
}
```

This is enough to have the default responsive behavior.

If you want custom responsive behavior by controlling the height and/or width of the fretboard dynamically, reset the height and/or width value from your **fretboard-container** CSS class. Then create a **dimensionsFunc** property in your configuration object which returns a height and/or width property (see the <a href="https://github.com/fmodica/fretboard/wiki/Configuration-and-API">Configuration / API section </a> for configuration details).

Below is an example **fretboard-container** element with its width defined in CSS, but the height is reset so that it does not have the value defined in the <a href="https://github.com/fmodica/fretboard/blob/master/styles/styles.css">default styles</a>, which means it should be calculated it in the **dimensionsFunc** property of the configuration object:

CSS: 

```
.fretboard-container {
    width: 100%;
    height: initial;
}
```

JS:
 
```
var dimensionsFunc = function ($fretboardContainer, $fretboardBody, settings) {
    var numStrings = settings.tuning.length;

    return {
       height: numStrings * 32
    };
};

$(".my-fretboard-js").fretboard({
    dimensionsFunc: dimensionsFunc
});
```

You can also change how most of the other fretboard elements look directly with CSS. Below is the default style for a clicked note:

```
.fretboard-container .note.clicked {
    background: blue;
    border: 1px solid white;
    opacity: 1;
}
```

## Themes
To create a new theme you can simply add a CSS class to your fretboard:

```
div class="my-fretboard-js dark-theme"></div>
```

Then target that CSS class in your styles:

```
.fretboard-container.dark-theme .fretboard-body {
    background-color: black;
}

.fretboard-container.dark-theme .string {
    background: white;
}

.fretboard-container.dark-theme .note.clicked {
    background: green;
    border: 1px solid white;
}

.fretboard-container.dark-theme .note {
    border: 1px solid green;
}

.fretboard-container.dark-theme .fret-line {
    background: white;
}

.fretboard-container.dark-theme .note-circle {
    background: white;
}
```