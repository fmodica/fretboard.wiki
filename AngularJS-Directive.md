# AngularJS Responsive Fretboard Directive
This directive provides two-way data-binding between options on the configuration object and the fretboard. 

First you place the configuration object on your scope, using the same available properties described in the <a href="https://github.com/fmodica/responsive-fretboard.js/wiki/Configuration-and-API">Config/API documentation</a>:

```
$scope.config = {};
```

Then pass it into the directive:
```
<div fretboard fretboard-config='config'></div>
```

Change properties on the config object to have them automatically be updated in the UI. For example, you can programatically click (show) notes on the fretboard by placing them on the config object, in the same format as shown in the <a href="https://github.com/fmodica/responsive-fretboard.js/wiki/Configuration-and-API">Config/API documentation</a>:

```
$scope.clickedNotes = [{
        stringItsOn: {
            letter: "E",
            octave: 4
        },
        fret: 3,
        cssClass: "css-class-1"
    },{
        stringItsOn: {
            letter: "B",
            octave: 3
        },
        fret: 5,
        cssClass: "css-class-2"
    }, {
        stringItsOn: {
            letter: "G",
            octave: 3
        },
        fret: 4,
        cssClass: "css-class-3"
    }, {
        stringItsOn: {
            letter: "D",
            octave: 3
        },
        fret: 5
    }, {
        stringItsOn: {
            letter: "A",
            octave: 2
        },
        fret: 3
    }];
```

Any property that has a corresponding "set" function in the <a href="https://github.com/fmodica/responsive-fretboard.js/wiki/Configuration-and-API">Config/API documentation</a> can be changed this way as well. For example, to change the number of frets:

```
$scope.numFrets = 24;
```

Destroy your fretboard by setting the config to null:

``` 
$scope.config = null;
```