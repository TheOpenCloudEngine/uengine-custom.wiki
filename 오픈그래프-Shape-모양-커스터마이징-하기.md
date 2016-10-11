## Shape 의 디폴트 스타일을 정의해야 할 때

index.html 에서 다음과 같은 스크립트를 추가하도록 합니다.

### 일반 Shape 의 경우

예) OG.shape.bpmn.A_Task 의 기본 모양을 바꾸고자 할 경우

```
<script>
$(function(){
OG.shape.bpmn.A_Task.prototype.createShape = function () {
    if (this.geom) {
        return this.geom;
    }

    this.geom = new OG.geometry.Rectangle([0, 0], 100, 100);  ==> 기본 사각형 모양에서 시작한다.
    this.geom.style = new OG.geometry.Style({  ==>  기본 사각형 모양의 스타일을 변경한다.
        'fill-r': 1,
        'fill-cx': .1,
        'fill-cy': .1,
        "stroke-width": 1.2,   ==> 테두리 두께
        fill: 'r(.1, .1)#FFFFFF-#FFFFCC',  ==> 채우기 색상
        'fill-opacity': 1,   ==>  투명도
        r: '10'  ==>  테두리 곡선처리 반지름
    });

    return this.geom;
};
});
</script>
```

### 선 Shape 일 경우

```
<script>
$(function(){
OG.shape.EdgeShape.prototype.createShape = function () {
	if (this.geom) {
		return this.geom;
	}

	this.geom = new OG.Line(this.from, this.to);
	this.geom.style = new OG.geometry.Style({
		stroke: "black",  ==> 선 색
		fill: "none",
		"fill-opacity": 0,
		"stroke-width": 1.5,  ==> 선 두께
		"stroke-opacity": 1,  ==> 선 투명도
		"edge-type": "plain",
		"arrow-start": "none",  ==> 시작 모양(화살표 등)
		"arrow-end": "block",  ==> 끝 모양
		"stroke-dasharray": "- ",  ==> 선 모양(스트링 형태에 따라 점선 처리된다)
		"label-position": "center",
		"stroke-linejoin": "round",
		cursor: "pointer"
	});
	
	return this.geom;
};
});
</script>
```

### SVG 스타일

오픈그래프 스타일은 svg style 규칙을 따르므로 일반 css 와는 틀립니다.

svg style properties 는 [https://www.w3.org/TR/SVG/styling.html#SVGStylingProperties](https://www.w3.org/TR/SVG/styling.html#SVGStylingProperties) 를 참조하시길 바랍니다.


## 프로그래밍을 통해 동적으로 스타일을 변경해야 할때

```
<script>
//테두리 선 바꾸기
var element1 = canvas.drawShape([100, 100], new OG.shape.bpmn.A_HumanTask(), [80, 80]);
==> 모양 그리기
canvas.setShapeStyle(element1, {stroke: 'red'});
==> 그린 모양 스타일 변경

//채우기 색상
var element2 = canvas.drawShape([100, 100], new OG.shape.bpmn.A_HumanTask(), [80, 80]);
==> 모양 그리기
canvas.setShapeStyle(element2, {fill: 'red'});
==> 그린 모양 스타일 변경

//커스텀 선 스타일들 예제
var edgeShape1 = new OG.EdgeShape([450, 50], [600, 50], '');
var edgeShape2 = new OG.EdgeShape([450, 100], [600, 100], 'label');
var edgeShape3 = new OG.EdgeShape([450, 150], [600, 150], 'label');
var edgeShape4 = new OG.EdgeShape([450, 200], [600, 200], 'label');
canvas.drawShape(null, edgeShape1, null, {'edge-type': 'plain', "arrow-start": "none", "arrow-end": "open-wide-long"});
canvas.drawShape(null, edgeShape2, null, {'edge-type': 'straight', "arrow-start": "classic-wide-long", "arrow-end": "block-wide-long", 'stroke-dasharray': '-', 'stroke-width': 4});
canvas.drawShape(null, edgeShape3, null, {'edge-type': 'straight', "arrow-start": "none", "arrow-end": "diamond-wide-long", 'stroke-dasharray': '.', 'stroke-width': 6});
canvas.drawShape(null, edgeShape4, null, {'edge-type': 'straight', "arrow-start": "none", "arrow-end": "oval-wide-long", 'stroke-dasharray': '-.'});
</script>
```

