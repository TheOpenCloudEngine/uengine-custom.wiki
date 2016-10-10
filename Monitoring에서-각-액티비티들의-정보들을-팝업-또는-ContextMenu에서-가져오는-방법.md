### Monitoring상태에서 각 액티비티들의 속성값을 가져오는 방법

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

    @ServiceMethod(inContextMenu = true, target = ServiceMethod.TARGET_POPUP)//, where = "running")
    public void showDetails( @AutowiredFromClient(payload="instanceId") InstanceMonitorPanel instanceMonitorPanel, @Payload("element")IElement element){
        DataInputActivity dataInputActivity = (DataInputActivity)getRealActivity();
        MetaworksRemoteService.wrapReturn(new ModalWindow(new Label("detail for " + getElement().getName() + " and the instanceId is " + instanceMonitorPanel.getInstanceId()), "title"));
    }

}

```



ActivityView를 상속한 각 각의 커스텀 액티비티 뷰에서 실제 현재 클릭한 액티비티의 정보는 getRealActivity()메소드를 통해서 가져올 수 있다. 해당 액티비티로 캐스팅해서 사용하면 프로퍼티 속성에서 세팅한 값들을 가져와 사용할 수 있다.