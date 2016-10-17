다음 DataInputActivityView 클래스는 마우스가 오버되면 해당 엘리먼트의 내용을 로그에 출력하도록 확장하였다. 서버사이드로 @ServiceMethod 를 통하여 이벤트를 걸 수 있지만, 서버로 값을 보내는 경우 비용이 높기 때문에 클라이언트 사이드에서만 동작하도록 ejs.js 만을 오버라이드하여 구현한 예제이다.

### DataInputActivityView.ejs.js
```
var com_abc_activitytype_view_DataInputActivityView = function(objectId, className){

    org_uengine_kernel_view_ActivityView.apply(this, new Array(objectId, className));

    $(this.element).mouseup({objectId: this.objectId}, function (event, ui) {
        var view = mw3.objects[event.data.objectId];
        var activity = view.element;

        console.log(activity.name);
        console.log(activity.inputValue);
        console.log(activity.outValue);
    });

}
extend(com_abc_activitytype_view_DataInputActivityView, "org_uengine_kernel_view_ActivityView");


```

### DataInputActivityView.ejs
ejs 는 상위클래스인 ActivityView.ejs의 내용을 복사해왔다. 내용이 많다면 복사하기 보다 include 를 사용해야 한다.
```
<%=fields.element.here()%>
```


#### 참고
1. [메타웍스 컴포넌트 상속 구조](https://github.com/TheOpenCloudEngine/metaworks/wiki/Extending-Metaworks-Components)