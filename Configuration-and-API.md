# Configuration / API

You can pass a configuration object in when initializing the 

```
$(".my-fretboard-js").fretboard({
    // Configuration properties
});
```

Then you can interact with the fretboard via the API:

```
var fretboardInstance = $(".my-fretboard-js").data('fretboard');
```

## Configuration Properties

**tuning**: An array of note objects that represents the tuning, from high to low. Each note object has a "letter" and "octave" property. The default array represents Standard E Tuning:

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

Change the tuning via the API:

``` 
fretboardInstance.setTuning(someOtherTuning);
```

**numFrets**: 16 by default

Change the number of frets via the API:

``` 
fretboardInstance.setNumFrets(24);
``` 

**isChordMode**: A boolean which when true means that only one note can be clicked on a string at a time. It defaults to true. Set it to false when you want to allow the user to click scales onto the fretboard. 

Change chord mode via the API:

```
fretboardInstance.setChordMode(false);
```

**noteClickingDisabled**: If this is true a user cannot click a note. This might be useful if you are taking information about the fretboard and sending it to the server and you don't want someone to be able to click during that time (kind of like disabling a form's submit button while the form is being submitted).

Enable / disable note clicking via the API:

```
fretboardInstance.setNoteClickingDisabled(true);
```

**allNoteLetters**: An array of strings which represent how the note letters are displayed. There must be 12 items in this array. The lowest item should represent the note at which the octave number is incremented. The default array is:

```
["C", "C#/Db", "D", "D#/Eb", "E", "F", "F#/Gb", "G", "Ab/G#", "A", "A#/Bb", "B"]
```

This cannot yet be changed via the API. It can only be set on the configuration object. Note that you will see note letters instead of note intervals when the "noteMode" property is set to "letter" (more information below). This is the default.

**noteMode**: This determines whether to show the note letters or intervals. It defaults to "letter". Set it to "interval" to show note intervals instead of letters. The **intervalSettings** below controls how they appear.

Change the note mode via the API:

```
fretboardInstance.setNoteMode("interval");      
```

**intervalSettings**: When "noteMode" (above) is set to "interval" then the "intervals" property on this object determines how the intervals are displayed. This object also has a "root" property to serve as the root interval. The default is:

```
{
    intervals: ['1', 'b2', '2', 'b3', '3', '4', 'b5', '5', 'b6', '6', 'b7', '7'],
    root: "C"
}
```

Thus given the above object if you had clicked the notes C, Eb, and G, Bb, C# onto the fretboard, they would show as "1, b3, 5, b7, b9". If you clicked the same notes (C, Eb, and G, Bb, C#) but changed the "intervalSettings" object to the following:

```
{
    intervals: ['R', 'b2/b9', '9', 'b3/#9', '3', '4/11', 'b5/#11', '5', 'b6/#5', '6/13/bb7', 'b7', '7'],
    root: "G"
}
```

you would instead see "4, b6, 1, b3/#9, b5/#11", since the intervals will display according to this "intervals" array and are now relative to the root "G".

Change the interval settings via the API:

```
fretboardInstance.setIntervalSettings({
    intervals: ['1', 'b2', '2', 'b3', '3', '4', 'b5', '5', 'b6', '6', 'b7', '7'],
    root: "C#/Db"
});
```

**animationSpeed**: This determines how fast the fretboard body and all inner elements are animated. The default is 400 (ms). 

This cannot yet be changed via the API. It can only be set on the configuration object. 

**noteCircleList**: An array of fret numbers where a circle is displayed to mark the fret. The default array is:

```[3, 5, 7, 9, 12, 15, 17, 19, 21, 24]```

This cannot yet be changed via the API. It can only be set on the configuration object. 

**dimensionsFunc**: The default function will make the ".fretboard-body" element grow via animation to meet the width and height of its container, which is the ".fretboard-container" element. Technically, this means you can simply set the ".fretboard-container" height/width in CSS, and that will often be sufficient for responsive behavior. But you can supply your own dimensionsFunc function if you want the height/width of the fretboard body to be a complex function of perhaps the number of strings, frets, etc.

Here is an example dimensionsFunc override. You are passed the ".fretboard-container" and ".fretboard-body" as jQuery objects. You then return an object with height and/or width properties:

```
function ($fretboardContainer, $fretboardBody, settings) {
    var numStrings = settings.tuning.length;

    return {
        height: numStrings * 32
        // width too if you like
    };
}
```

This cannot yet be changed via the API. It can only be set on the configuration object. 

**onClickedNotesChange**: An array of functions (callbacks) to be executed when notes are clicked on (or removed) from the fretboard. The callbacks will execute when a user clicks a note in the UI. They will also be executed when you call **setClickedNotes**, **clearClickedNotes**, **setTuning**, **setNumFrets**, or **changeIntervalSettings**,  via the API. This is because removing frets/strings or changing interval settings may remove or change clicked notes in those areas, or change their "stringItsOn" property. Thus you should be notified of the potential change. 

An example array of callbacks might contain one function to capture the clicked notes, and another function to do something else:

```
[function() {
    var notes = fretboardInstance.getClickedNotes();
}, function() {
    console.log("Do something else");
}]
```

Add another callback function to execute when notes are clicked on (or removed from) the fretboard via the API:

```
fretboardInstance.addNotesClickedListener(function() {
    // Do a third thing
});
```

## Additional API Methods

You can programatically click (show) notes on the fretboard. Here is an example of programatically clicking the notes of a Cmaj7 chord onto the fretboard. If you provide a "cssClass" property it will be added to the notes, so you can distinguish between notes programatically set by you, and notes clicked by the user:

```
var clickedNotes = [{
        stringItsOn: {
            letter: "E",
            octave: 4
        },
        fretNumber: 3,
        cssClass: "css-class-1"
    },{
        stringItsOn: {
            letter: "B",
            octave: 3
        },
        fretNumber: 5,
        cssClass: "css-class-1"
    }, {
        stringItsOn: {
            letter: "G",
            octave: 3
        },
        fretNumber: 4,
        cssClass: "css-class-1"
    }, {
        stringItsOn: {
            letter: "D",
            octave: 3
        },
        fretNumber: 5,
        cssClass: "css-class-1"
    }, {
        stringItsOn: {
            letter: "A",
            octave: 2
        },
        fretNumber: 3,
        cssClass: "css-class-1"
    }];
        
fretboardInstance.setClickedNotes(clickedNotes);
```

Get all notes that are currently clicked (shown) on the fretboard:

```
var clickedNotes = fretboardInstance.getClickedNotes();
```

Unclick (hide) all of the clicked notes:

``` 
fretboardInstance.clearClickedNotes();
```
Learn about styling the fretboard:

<a href="https://github.com/fmodica/responsive-fretboard.js/wiki/Styling">Learn about styling the fretboard</a>