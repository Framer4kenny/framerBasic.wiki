### Sketch에서 Import 시 팁
- Import 이후 스크롤
- ScrollComponent.wrap(), Framer.Importer.load("")
   - 사례1)
```
# Import file "tPXbanner"
sketch = Framer.Importer.load("imported/tPXbanner@1x")

# wrapping sketch content area  
scroll = ScrollComponent.wrap(sketch.tContent)
```
- ScrollGrop 이름 활용, scrollHorizontal/contentInset 활용
   - 사례2)
```
# Import file "scrollTest"
sketch = Framer.Importer.load("imported/scrollTest@1x")
scrollBox = ScrollComponent.wrap sketch.scrollGroup

#스크롤 
scrollBox.scrollHorizontal = false
scrollBox.contentInset = 
	top: 20
	bottom: 200
```

- 스케치 임포트 시 이름을 변수로 사용
```
# sketch를 사용할 경우 레이어 이름을 변수로 바로 사용
Utils.globalLayers(sketch)
```