### Animation 
- Default Animation
```
Framer.Defaults.Animation = 
	curve: “spring(100,10,1)”
```

- states Animation Setting
```
weatherCard.states.animationOptions = 
	curve: "spring(200,30,0)"
```

- Animation Looping (Utils.interval)
```
layerA = new Layer
layerA.center()

layerA.states.add
	rotated:
		rotation:90
		borderRadius: 100

Utils.interval 2, ->
	layerA.states.next()