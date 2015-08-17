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
var isChordMode = false;

fretboardInstance.setChordMode(isChordMode);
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

You may want to call this whenever a "notesClicked" event is triggered, to stay updated with what the user is doing.

```
$(".my-fretboard-js").on("notesClicked", function() {
    var clickedNotes = fretboardInstance.getClickedNotes();
});
```

Disable/enable note clicking:

```
var isDisabled = true;

fretboardInstance.setNoteClickingDisabled(isDisabled);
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
var numFrets = 15;

fretboardInstance.setNumFrets(numFrets);
``` 

Unclick all of the clicked notes:

``` 
fretboardInstance.clearClickedNotes();
```

Check out how to style the fretboard:

https://github.com/fmodica/responsive-fretboard.js/wiki/Styling