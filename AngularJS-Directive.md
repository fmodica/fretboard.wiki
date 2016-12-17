# AngularJS Fretboard Directive
This directive provides two-way data-binding between options on the configuration object and the fretboard. 

First you place the configuration object on your scope, using the same available properties described in the <a href="https://github.com/fmodica/fretboard.js/wiki/Configuration-and-API">Config/API documentation</a>:

```
$scope.config = {};
```

Then pass it into the directive:
```
<div fretboard fretboard-config='config'></div>
```

Change properties on the config object to have them automatically be updated in the UI. For example, you can programatically click (show) notes on the fretboard by placing them on the config object, in the same format as shown in the <a href="https://github.com/fmodica/fretboard.js/wiki/Configuration-and-API">Config/API documentation</a>:

```
$scope.config.clickedNotes = [{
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
```

If a user clicks a note onto the fretboard it will automatically be placed in the **clickedNotes** array of your config object.

Any property that has a corresponding "set" function in the <a href="https://github.com/fmodica/fretboard.js/wiki/Configuration-and-API">Config/API documentation</a> can be changed by placing the new value on your config. For example, to change the number of frets:

```
$scope.config.numFrets = 24;
```

Note that the directive is watching references on the config object, so if you want to update an object or an array you should place an entirely new one on the config.

Destroy your fretboard by setting the config to null:

``` 
$scope.config = null;
```