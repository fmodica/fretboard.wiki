You can interact with the fretboard via the API.

Initialize and get the fretboard instance:

```
$(".my-fretboard-js").fretboard({
    // Configuration properties
});

var fretboardInstance = $(".my-fretboard-js").data('fretboard');
```

Set chord mode (true to allow clicking of chords, false for scales)

```
fretboardInstance.setChordMode(false);
```
        
Trigger note clicks. Here is an example of programatically clicking a Cmaj7 chord onto the fretboard with an optional CSS class if you want to control styling of different notes:

```
var clickedNotes = [{
        stringItsOn: {
            letter: "E",
            octave: 4
        },
        fretNumber: 3,
        cssClass: "green"
    },{
        stringItsOn: {
            letter: "B",
            octave: 3
        },
        fretNumber: 5,
        cssClass: "green"
    }, {
        stringItsOn: {
            letter: "G",
            octave: 3
        },
        fretNumber: 4,
        cssClass: "green"
    }, {
        stringItsOn: {
            letter: "D",
            octave: 3
        },
        fretNumber: 5,
        cssClass: "green"
    }, {
        stringItsOn: {
            letter: "A",
            octave: 2
        },
        fretNumber: 3,
        cssClass: "green"
    }];
        
fretboardInstance.setClickedNotes(clickedNotes);
```

Get all notes that were clicked by the user or set programatically:

```
var clickedNotes = fretboardInstance.getClickedNotes();
```

Disable/enable note clicking:

```
fretboardInstance.setNoteClickingDisabled(true);
```

Change the tuning by passing in a new tuning array. For example, to change to Drop D:

``` 
var tuning = [{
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
        letter: "D",
        octave: 2
    }];
    
fretboardInstance.setTuning(tuning);
```    
    
Change the number of frets: 

``` 
fretboardInstance.setNumFrets(24);
``` 

Unclick all of the clicked notes:

``` 
fretboardInstance.clearClickedNotes();
```

Change the note mode to "letter" to show note letters or "interval" to show intervals:

```
fretboardInstance.setNoteMode('interval'); // or "letter"      
```

Change the interval settings to show intervals differently or relative to a different root (this only applies if noteMode is set to "interval"):

```
fretboardInstance.setIntervalSettings({
    intervals: ['1', 'b2', '2', 'b3', '3', '4', 'b5', '5', 'b6', '6', 'b7', '7'],
    root: "G"
});
```

Add a callback function to execute when notes are clicked onto (or removed from) the fretboard:

```
fretboardInstance.addNotesClickedListener(function() {
    // Do something
});
```
 
Learn about styling the fretboard:

https://github.com/fmodica/responsive-fretboard.js/wiki/Styling