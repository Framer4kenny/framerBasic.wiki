- Edge Swipe
```
swipeLayer = new Layer
	width: Screen.width, height: Screen.height
	backgroundColor: "aqua"

Screen.onEdgeSwipeLeft (event) ->
	swipeLayer.x = event.offset.x
	print "edgeswiping"
	
Screen.onEdgeSwipeEnd (event) ->
	swipeLayer.animate
		properties:
			x: 300
		time:0.1
	print "end"
```