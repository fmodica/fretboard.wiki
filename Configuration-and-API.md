# Configuration / API

You can pass a configuration object in when initializing the fretboard:

```
$(".my-fretboard-js").fretboard({
    // Configuration properties
});
```

Then you can interact with the fretboard via the API:

```
var api = $(".my-fretboard-js").data('api');
```

## Configuration Properties

**allNoteLetters**: An array of strings which represent how the note letters are displayed. There must be 12 items in this array. The lowest item should represent the note at which the octave number is incremented. The default array is:

```
["C", "C#/Db", "D", "D#/Eb", "E", "F", "F#/Gb", "G", "Ab/G#", "A", "A#/Bb", "B"]
```

This cannot yet be changed via the API. It can only be set on the configuration object. Note that you will see note letters instead of note intervals when the "noteMode" property is set to "letter" (more information below). This is the default.

***

**tuning**: An array of note objects that represents the tuning. Each note object has a "letter" and "octave" property. The default array represents Standard E Tuning:

```
[{
    letter: "E",
    octave: 4
}, {
    letter: "B",
    octave: 3
}, {
    letter: "G",
    octave: 3
}, {
    letter: "D",
    octave: 3
}, {
    letter: "A",
    octave: 2
}, {
    letter: "E",
    octave: 2
}]
```

After initialization, you can change the tuning via the API:

``` 
api.setTuning(someOtherTuning);
```

***

**numFrets**: 15 by default

After initialization, you can change the number of frets via the API:

``` 
api.setNumFrets(24);
``` 

***

**isChordMode**: A boolean which when true means that only one note can be clicked on a string at a time. It defaults to true. Set it to false when you want to allow the user to click scales onto the fretboard. 

After initialization, you can change chord mode via the API:

```
api.setChordMode(false);
```

***

**noteClickingDisabled**: If this is true a user cannot click a note. This might be useful if you are taking information about the fretboard and sending it to the server and you don't want someone to be able to click during that time (kind of like disabling a form's submit button while the form is being submitted).

After initialization, you can enable / disable note clicking via the API:

```
api.setNoteClickingDisabled(true);
```

***

**noteMode**: This determines whether to show the note letters or intervals. It defaults to "letter". Set it to "interval" to show note intervals instead of letters. The **intervalSettings** below controls how they appear.

After initialization, you can change the note mode via the API:

```
api.setNoteMode("interval");      
```

***

**intervalSettings**: When "noteMode" (above) is set to "interval" then this property determines how the intervals are displayed. The default is:

```
{
    intervals: ['1', 'b2', '2', 'b3', '3', '4', 'b5', '5', 'b6', '6', 'b7', '7'],
    root: "C"
}
```

Thus given the object above, if you had clicked the notes C, Eb, and G, Bb, C# onto the fretboard, they would show as "1, b3, 5, b7, b2" since the intervals are relative to the root "C".

After initialization, you can change the interval settings via the API:

```
api.setIntervalSettings({
    intervals: ['1', 'b2', '2', 'b3', '3', '4', 'b5', '5', 'b6', '6', 'b7', '7'],
    root: "C#/Db"
});
```

***

**animationSpeed**: This determines how fast the fretboard body and all inner elements are animated. The default is 400 (ms). 

After initialization, you can change the animation speed via the API:

```
api.setAnimationSpeed(1000);
```

***

**noteCircles**: An array of fret numbers where a circle is displayed to mark the fret. The default array is:

```[3, 5, 7, 9, 12, 15, 17, 19, 21, 24]```

After initialization, you can change the note circles via the API:

```
api.setNoteCircles([0, 12, 24]);
```

***

**dimensionsFunc**: The default function will make the **fretboard-body** element grow via animation to meet the width and height of its container, which is the **fretboard-container** element. If you want custom responsive behavior, define this function yourself:

```
var dimensionsFunc = function ($fretboardContainer, $fretboardBody, settings) {
    var numStrings = settings.tuning.length;

    return {
        height: numStrings * 32
        // width too if you like
    };
}
```

Your calculated height and/or width will be placed on the **fretboard-body** element. 

After initialization, you can change the dimensions function via the API:

```
var newFunc = function($fretboardContainer, $fretboardBody, settings) {
    var numStrings = settings.tuning.length;
    var numFrets = settings.numFrets;

    return {
        height: numStrings * 26,
        width: numFrets * 25
    };
};

api.setDimensionsFunc(newFunc);
```

See the <a href="https://github.com/fmodica/fretboard/wiki/Styling">Styling section</a> for more details.

***

**notesClickedCallbacks**: An array of functions (callbacks) to be executed when notes are clicked on / off the fretboard by the user. 

An example array of callbacks might contain one function to capture the clicked notes, and another function to do something else:

```
[function() {
    var notes = api.getClickedNotes();
}, function() {
    console.log("Do something else");
}]
```

Add a callback via the API:

```
api.addNotesClickedCallback(function() {
    // Do a third thing
});
```

Remove a callback via the API:

```
api.removeNotesClickedCallback(functionName);
```

***

## Additional API Methods

**setClickedNotes**: You can programatically click (show) notes on the fretboard. Here is an example of programatically clicking the notes of a Cmaj7 chord onto the fretboard. If you provide a **cssClass** property, that class will be added to the note in the DOM. This can be useful if you want to distinguish between notes clicked programatically, and notes clicked by the user. The CSS class will be removed once the user interacts with the note.

```
var cMaj7Notes = [{
    string: {
        letter: "E",
        octave: 4
    }, notes: [{
        fret: 3,
        cssClass: "red"
    }]
}, {
    string: {
        letter: "B",
        octave: 3
    }, notes: [{
        fret: 5,
        cssClass: "red"
    }]
}, {
    string: {
        letter: "G",
        octave: 3
    }, notes: [{
        fret: 4,
        cssClass: "red"
    }]
}, {
    string: {
        letter: "D",
        octave: 3
    }, notes: [{
        fret: 5,
        cssClass: "red"
    }]
}, {
    string: {
        letter: "A",
        octave: 2
    }, notes: [{
        fret: 3,
        cssClass: "red"
    }]
}];

api.setClickedNotes(cMaj7Notes);
```

This will add to the notes that are currently clicked on the fretboard. So if you are in chord mode, or note clicking is disabled, this API call will ignore those settings and click notes even though the user cannot. If you want this API call to obey the current settings (behave like the user) pass an additional boolean:

```
api.setClickedNotes(cMaj7Notes, true);
```

**clearClickedNotes**: Clear (hide) all of the clicked notes:

``` 
api.clearClickedNotes();
```

**getClickedNotes** Get all notes that are currently clicked (shown) on the fretboard:

```
var clickedNotes = api.getClickedNotes();
```

Note that **getClickedNotes** may return note objects that have more information than you currently have about each clicked note, such as the letter/octave and the interval of the clicked note. So you may want to call **getClickedNotes** after you call **setClickedNotes** or **setIntervalSettings**. You may also want to call **getClickedNotes** after calling **setTuning** or **setNumFrets**, because altering the fretboard may remove clicked notes.

***

**getAllNotes**: Get all of the notes on the fretboard (clicked or unclicked):

```
api.getAllNotes();
```

**destroy**: Destroy the fretboard:

```
api.destroy();
```

***

Learn about <a href="https://github.com/fmodica/fretboard.js/wiki/Styling">styling the fretboard</a>