# AngularJS Responsive Fretboard Directive
This directive provides two-way data-binding between options on the configuration object and the fretboard. First you place the configuration object on your scope:

```
// Use the default options
$scope.config = { // Your config properties here };
```

Then pass it into the directive:
```
<div fretboard fretboard-config='config'></div>
```

Change properties on the config object to have them automatically be updated in the UI. For example, you can programatically click (show) notes on the fretboard by placing them on the config object:

```
$scope.clickedNotes = [ // Your notes here ];
```
