### Modulate 
- 스크롤 시 배너 이동
- 모듈레이트 ()안에는 1)움직임1, 2)움직임1의 범위, 3) 움직임 1에 반응하는 변수의 범위 순으로 입력
```
scroll.onMove -> 
# 	print scroll.scrollY
	sketch.banner.y = Utils.modulate(scroll.scrollY, [0,500],[635,685],true)  
```

- Modulate 활용, 속도 조절 #1 (세로 슬라이드)
```
slow = new Layer
	backgroundColor: "rgba(128,0,0,1)"
	x: Align.left()

fast = new Layer
	backgroundColor: "rgba(153,153,153,1)"
	x: Align.center()

drag = new Layer
	backgroundColor: "rgba(0,255,128,1)"
	x: Align.right()
	
drag.draggable.enabled = true
drag.draggable.horizontal = false

drag.onMove ->
	slow.y = Utils.modulate(drag.y, [0, Screen.height], [0, Screen.height/2])
	fast.y = Utils.modulate(drag.y, [0, Screen.height], [0, Screen.height*2])
```

- Modulate 활용, 속도조절 #2 (가로 슬라이드)
```
BG = new BackgroundLayer
	backgroundColor: "black"
	
container = new Layer
	height: 100
	width: 500
	x: 100 
	y: Align.center
	backgroundColor: "blue"

thumb01 = new Layer
	x: 100
	y: Align.center
	height: 100
	width: 100
	backgroundColor: "aqua"
print thumb01.x
	
thumb02 = new Layer
	x: Align.center
	y: Screen.height/2 + 100
	height: 100
	width: 100
	backgroundColor: "orange"

thumb01.draggable.enabled = true
thumb01.draggable.vertical = false
thumb01.draggable.overdrag = false
thumb01.draggable.constraints = container.frame

thumb01.onMove (event, layer) ->
	thumb02.rotation = Utils.modulate(thumb01.x,[100,500],[0,45],true)
```

- Modulate 활용, 컬러 변경
```
layerA = new Layer
	backgroundColor: "red"

layerA.draggable.enabled = true

# On move, transition its color to yellow 
layerA.on Events.Move, (offset) ->

    # Map the dragging distance to a number between 0 and 1 
    fractions = Utils.modulate(offset.x, [0, Screen.width], [0,1], true)
 
    # Mix the colors, enable the limit, transition in HUSL 
    layerA.backgroundColor =
        Color.mix("red", "yellow", fractions, true, "husl")
```