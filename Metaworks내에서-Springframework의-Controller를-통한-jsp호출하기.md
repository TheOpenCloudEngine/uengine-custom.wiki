#Configuration
## ABCElementViewActionDelegateForInstanceMonitoring.java

```
@Component
public class ABCElementViewActionDelegateForInstanceMonitoring extends ElementViewActionDelegateForInstanceMonitoring {


    @Override
    public void onDoubleClick(ElementView elementView) {

        ApplicationContext context = ApplicationContextRegistry.getApplicationContext();
        TaskAttributes taskAttributes = context.getBean(TaskAttributes.class);

        if (elementView instanceof AnalysisActivityView) {

            IFrame iFrame = new IFrame();
            iFrame.setSrc("/test/test.do");
            iFrame.setHeight("600px");
            iFrame.setWidth("500px");

            ModalWindow modal = new ModalWindow(iFrame, elementView.getElement().getDescription());
            modal.setHeight(600);
            modal.setWidth(500);
            modal.setTitle("TestJSP View");
            MetaworksRemoteService.wrapReturn(modal);
        } else if (elementView instanceof HiveActivityView
                || elementView instanceof SparkActivityView
                || elementView instanceof MapreduceActivityView) {


         ....
        }

``` 
ABCElementViewActionDelegateForInstanceMonitoring.java에서 시뮬레이션이후 화면에서 액티비티를 클릭시 jsp를 호출할 ActivityView를 등록한다.

예제에서는 AnalysisActivityView를 등록한다.

ModalWindow내에 IFrame를 삽입하므로써 위 코드와 같이 IFrame에 호출할 URI와 iframe의 size 속성을 설정하고 콘트롤러의 jsp를 호출하면 jsp를 호출할 수 있다.
ModalWindow 역시 해당 size속성을 설정할 수 있기 때문에 같이 size를 설정한다.

ModalWindow에 title를 설정할 수 있다. 설정하지 않으면 ModalWindow에 넘기는 객체 클래스명 (예제에서는 'IFrame')을 모달 팝업창의 타이틀로 기본으로 세팅된다.

### 테스트용 test-application.xml configuration의 일부
```
    <bean id="internalResourceViewResolver" class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <property name="viewClass" value="org.springframework.web.servlet.view.JstlView"/>
        <property name="prefix" value="/WEB-INF/views/"/>
        <property name="suffix" value=".jsp"/>
        <property name="order" value="1"/>
    </bean>

```

### /WEB-INF/views/test.jsp
```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>test</title>
</head>
<body>
OK Test Page
</body>
</html>
```

### Test용 TestController.java
```
@Controller
public class TestController {

    @RequestMapping(value = "test.do", method = RequestMethod.GET)
    public String getJsp() {

        return "test";
    }
}
```

