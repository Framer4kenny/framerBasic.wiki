Welcome to the framerBasic wiki!

- layer.push로 배열 안에 넣기

```
layers = []

for i in [0..3]
	layerA = new Layer
		width: screen.width
		height: 300
		y: 350 * i 
	layers.push(layerA)

layers[0].backgroundColor = "yellow"
layers[1].backgroundColor = "tomato"
layers[2].backgroundColor = "aqua"
layers[3].backgroundColor = "white"
```