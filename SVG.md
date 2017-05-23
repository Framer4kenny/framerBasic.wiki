https://blog.framer.com/working-with-svg-paths-in-framer-43d3c2d08adc <br>
https://github.com/joshpuckett/FramerModules

### SVG Animation
* check point
   * pathToSVG plugin을 설치
   * sketch에서 라인을 그린 후, 마우스 우클릭, Copy SVG code선택
   * framer에서 paste
   * 전체 코드 중 path d에 대항하는 point값만 복사
   * ""안에 있는 수치값 중 맨 앞에는 M, 맨 뒤에는 z를 붙여서 path: 뒤에 paste

아래 코드 참고. :)

```
BG = new BackgroundLayer
	backgroundColor: "gray"

{SVGLayer} = require "SVGLayer"

layer = new Layer
	width: 400
	height: 400
	borderWidth: 2
	borderColor: "white"
	x: Align.center
	y: Align.center(-30)

svg = new SVGLayer
	dashOffset: 0
	strokeWidth: 10
# 	fill: "red"
# 	linecap: "round"
	width: 300
	height: 300
	path: '<path d ="M0.49609375,209.269531 C58.9128018,201.680636 110.907593,179.499646 156.480469,142.726562 C202.053344,105.953479 235.604125,59.1071245 257.132813,2.1875"></path>'	
	
# 	path: '<path d ="M84.9140625 271.164062 195.636719 177.148438 311.566406 311.789062 133.398438 460.789062 61.21875 364.691406 183.398438 266.511719 222.632812 315.511719 156.703125 367.59375"></path>'
#
 	
svg.center()

svg.animate
	properties:
		dashOffset: 1
```


* 아래는 계란후라이..ㅎㅎ
```
BG = new BackgroundLayer
	backgroundColor: "gray"

{SVGLayer} = require "SVGLayer"

layer = new Layer
	width: 500
	height: 500
	borderWidth: 2
	borderRadius: "100%"
	borderColor: "white"
	backgroundColor: "white"
	x: Align.center
	y: Align.center(0)

svg = new SVGLayer
	dashOffset: 0
	stroke: "yellow"
	strokeWidth: 20
	fill: "orange" 
	linecap: "round"
	width: 800
	height: 800
	path: '<path d ="M103.696972,0 C135.443975,2.5461428 159.760473,12.8326011 176.646467,30.859375 C201.975456,57.8995358 204.185529,72.7665574 204.185529,107.277344 C204.185529,141.78813 191.649545,160.383915 176.646467,175.789063 C161.643388,191.19421 142.757748,204.347249 107.837873,206.207031 C72.9179973,208.066814 55.3084387,200.404091 36.6308416,183.246094 C17.9532446,166.088097 1.51426717,147.205415 0.14646663,107.277344 C-1.22133391,67.349272 6.8261178,51.2968223 31.2441229,26 C47.5227929,9.13545181 71.6737425,0.468785142 103.696972,0 Z"></path>'	
	x: Align.center(160)
	y: Align.center(-125)
	
svg.parent = layer
svg.animate
	properties:
		dashOffset: 1
```