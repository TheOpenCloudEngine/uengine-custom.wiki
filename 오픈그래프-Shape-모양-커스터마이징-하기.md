## Shape 의 디폴트 스타일을 정의해야 할 때

index.html 에서 다음과 같은 스크립트를 추가하도록 합니다.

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
### SVG 스타일

오픈그래프 스타일은 svg style 규칙을 따르므로 일반 css 와는 틀립니다.

svg style properties 는 [https://www.w3.org/TR/SVG/styling.html#SVGStylingProperties](https://www.w3.org/TR/SVG/styling.html#SVGStylingProperties) 를 참조하시길 바랍니다.