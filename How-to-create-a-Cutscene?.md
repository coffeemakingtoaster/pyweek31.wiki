## cut_scene.createCutScene
```python
cut_scene.createCutScene([<message>, {'time': <time>, 'color': <color>}])
```

`<message>` text to display

`<time>` (optional) time to wait till you can press space

`<color>` (optional) color of your text

WARNING: props must be at least an empty object (if someone knows how to fix that: DO it! )


### Example
```python
ui.cut_scene.createCutScene([
     ['Ahh where I am?', { 'color': (255, 0, 0), 'time': 100}],
     ['Where is my thomy mayonnaise?', {'color': (255, 255, 0), 'time': 900}],
     ['Maybe the one dog ate it...', {'color': (255, 0, 255)}],
     ['hehehehehe', {}],
])
```