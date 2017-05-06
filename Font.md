### Font 설정하기
- Font 설정 (Layer, html/style활용)
```
labelTest = new Layer
	backgroundColor: "transparent"
	width: 450
	y: Align.center
	x: Align.center

labelTest.html = "HelloWorld!"
labelTest.style = 
	"font-size": "2.9em"
	"font-family": "HeveticaNeue" 
	"color" : "gray"
```