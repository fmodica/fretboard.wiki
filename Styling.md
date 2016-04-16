The majority of the fretboard's HTML elements (which represent strings, frets, notes, etc.) are absolutely positioned and animated in JavaScript. This means that you can't really change WHERE elements are. But you have control over how the elements look.

The fretboard itself has a CSS class of **fretboard-body** and you can set things like its background (maybe use a cool image!), border, box-shadow etc.

```
.fretboard-container .fretboard-body {
    background: wheat;
    border: 1px solid gray;
}
```

By default the **fretboard-body** element grows to meet the height/width of its container, the **fretboard-container** element. So if you want the fretboard height/width to be pixel or percentage value that never changes, just set that in your CSS on the **fretboard-container** class.

If you want to control the height and/or width of the fretboard dynamically, remove that value from your **fretboard-container** CSS class. Then create a **dimensionsFunc** property in your configuration object with returns a height and/or width property (see the Configuration / API section for the details).

Below is an example **fretboard-container** element. The width is defined in CSS, but the height is left out, which means you should calculate it in your **dimensionsFunc**.

```
.fretboard-container {
    overflow: hidden;
     /* If width is calculated in the JS leave it out here */
    width: 100%;
    /* At a certain point it doesn't make sense for the fretboard
       size to decrease, so we set a min-width. A scroll-bar will 
       be displayed.*/
    min-width: 700px;
    /* If height is calculated in the JS leave it out here */
    /* height: 210px; */
    margin: 0 auto;
}
```

You can also change how most of the other fretboard elements look directly with CSS. Below is the default note style:

```
.fretboard-container .note {
    border-radius: 50%;
    border: 1px solid black;
    width: 28px;
    height: 28px;
    position: absolute;
    cursor: pointer;
    z-index: 10;
    
    /* These will be animated */
    opacity: 0;
    transition: opacity .15s linear;
    -moz-transition: opacity .15s linear;
    -webkit-transition: opacity .15s linear;
    -ms-transition: opacity.15s linear;
    -o-transition: opacity .15s linear;
    
    background: white;
}
```

See the index.html for an example of 2 fretboards. One is using the default CSS, and another (commented out) has an astronomy theme (why would I do this? I don't know. I majored in astronomy. Whatever...)