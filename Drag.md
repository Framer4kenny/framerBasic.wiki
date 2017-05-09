### Drag 탄성 제거
- momentum을 false로 -> 정확히 터치가 멈춘 지점에서 정지
```
nvBT.draggable.enabled = true
nvBT.draggable.momentum = false
```

### Drag Lock
- Drag 방향설정 (draggable.horizontal/vertical)
```
drag = new Layer
drag.draggable.enabled = true
drag.draggable.horizontal = false
drag.draggable.overdrag = false
#container라는 레이어 내에서만 이동 시
drag.draggable.constraints = container.frame
```

### Point 확인
- 드래그 위치 알기 (layerStartPoint)
```
layerA.on Events.DragStart, ->
	print layerA.draggable.layerStartPoint
```
