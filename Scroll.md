### 페이징 스크롤 포지션
- 현재 변화 포지션: "change:currentPage"
- 포지션 호출: horizontalPageIndex(page.currentPage)

```
page.on "change:currentPage", ->
# 	print page.currentPage.x
# 	print page.horizontalPageIndex(layerA)
# 	print page.horizontalPageIndex(layerB)
# 	print page.horizontalPageIndex(layerC)
# 	print page.horizontalPageIndex(page.currentPage)

	if page.horizontalPageIndex(page.currentPage) == 0
		paging01.opacity = 1
		paging02.opacity = .3
		paging03.opacity = .3

	else if page.horizontalPageIndex(page.currentPage) == 1
		paging01.opacity = .3
		paging02.opacity = 1
		paging03.opacity = .3
		
	else if page.horizontalPageIndex(page.currentPage) == 2
		paging01.opacity = .3
		paging02.opacity = .3
		paging03.opacity = 1
```

### Scroll Lock
- scrollVertical/Horizontal
```
pageBox = new PageComponent
	width: Screen.width
	height: Screen.height
	scrollHorizontal: true
	scrollVertical: false
	directionLock: true
```

- diretionLock
```
# 스크롤이 지맘대로 일 때 확인 
myScroll = new ScrollComponent
myPage = new PageComponent
  superLayer: myScroll 

# 한방향으로만 스크롤 페이징되도록 제어
myScroll.directionLock = true
myPage.directionLock = true
```

### mouse scroll 
```
ScrollBox = new ScrollComponent
	width: Screen.width
	height: Screen.height
	scrollHorizontal: false

ScrollBox.mouseWheelEnabled = true
```