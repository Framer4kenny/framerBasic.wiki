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

- mouse scroll 
```
ScrollBox = new ScrollComponent
	width: Screen.width
	height: Screen.height
	scrollHorizontal: false

ScrollBox.mouseWheelEnabled = true
```