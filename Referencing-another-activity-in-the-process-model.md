# 하나의 엘리먼트에서 모델 전체의 다른 엘리먼트를 얻어내기 위한 방법

예제는 전체 엘리먼트에서 연결된 이전 액티비티를 얻어내는 방법을 보여줍니다. @AutowiredFromClient 의 payload 옵션을 통하여 필요한 액티비티만을 필터링하여 가져옵니다. payload 옵션을 주지 않으면 전체 Canvas 를 서버로 보내기 때문에 성능이 떨어집니다.

타입이 DataInputActivityView 인 elementViewList 의 요소 중에서 현재 액티비티(value)의 이전 액티비티인 (toEdge==value.fromEdge) 것만을 담아서 서버로 보낸다.

```
@ServiceMethod(...)
    public Object showProperty(
                @AutowiredFromClient(payload = "elementViewList[__className=='com.abc.activitytype.view.DataInputActivityView' && toEdge==value.fromEdge].element.outValue.name") Canvas canvas
   ...
    )
```

아래는 전체 예시입니다. 넘겨받은 canvas 에서 이전 액티비티를 찾아와서 현재의 액티비티에 해당 변수를 복제해오는 예시입니다.

```

public class DataInputActivityView extends ActivityView {

    @ServiceMethod(callByContent = true, eventBinding = EventContext.EVENT_DBLCLICK, target = ServiceMethodContext.TARGET_POPUP)
    public Object showProperty(
                @AutowiredFromClient(payload = "elementViewList[__className=='com.abc.activitytype.view.DataInputActivityView' && toEdge==value.fromEdge].element.outValue.name") Canvas canvas,
                @AutowiredFromClient ProcessVariablePanel processVariablePanel,
                @AutowiredFromClient Session session
    ) throws Exception {

        DataInputActivity dia = (DataInputActivity) getElement();
        if(canvas.getElementViewList()!=null
                && canvas.getElementViewList().size() > 0
                && (dia.getOutValue()==null || dia.getOutValue().getName()==null)
                && ((DataInputActivity)canvas.getElementViewList().get(0).getElement()).getOutValue()!=null){

            dia.setOutValue(((DataInputActivity)canvas.getElementViewList().get(0).getElement()).getOutValue());
        }

        return showProperty();
    }
}

```

# 변형된 예시들

다음 예시는 복잡한 상황에서 하나 이상의 모든 유형의 이전 액티비티를 얻어오는 변형된 예시입니다.
```
@AutowiredFromClient(
   payload = "elementViewList[value.fromEdge.indexOf(toEdge) > -1].element"
) Canvas canvas
```