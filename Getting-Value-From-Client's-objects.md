# EJS 와 Ejs.js (Face helper) 내에서 다른 클라이언트 오브젝트 얻어오기

## 방법1:  클라이언트 사이드에서 얻어오기 (mw3.getAutowiredObject(className))

### DataInputActivity.ejs
```
<div class="form-group">
    <label for="Input Table">Input Table:</label>
    <input type="text" class="form-control" id="InputTable" value="<%=value.inputTable%>">

    <label for="Input Table">Input Value:</label>
    <input type="text" class="form-control" id="InputValue" value="<%=value.inputValue%>">

    User Name: <%=mw3.getAutowiredObject("org.uengine.codi.mw3.model.Session").user.name%>
</div>

```

![](https://scontent-icn1-1.xx.fbcdn.net/t31.0-8/14195997_10207832483955654_2125280510012843484_o.jpg)

## 방법2:  서버 사이드에서 얻어오기 (@AutowiredFromClient)

### DataInputActivityView.java
```
public class DataInputActivityView extends ActivityView {

    @ServiceMethod(callByContent = true, eventBinding = EventContext.EVENT_DBLCLICK, target = ServiceMethodContext.TARGET_POPUP)
    public Object showProperty(
                @AutowiredFromClient ProcessVariablePanel processVariablePanel,
                @AutowiredFromClient Session session
    ) throws Exception {

        return showProperty();
    }


}
```

### DataInputActivity.java
```
public class DataInputActivity extends DefaultActivity {

    public DataInputActivity() {
        super();
        setName("Data Input");
        setComputeTable(new ComputeTable());
    }

    private Session session;   // 메타웍스의 AutowriedFromClient 필드 선언시는 public 으로, public getter 에 선언시는 private 이 가능
    @AutowiredFromClient
        public Session getSession() {
            return session;
        }
        public void setSession(Session session) {
            this.session = session;
        }

```


## 방법3:  액티비티의 실행타임에서 얻어오기

```
    @Override
    protected void executeActivity(final ProcessInstance instance) throws Exception {


        System.out.println("User info is " + MetaworksRemoteService.getComponent(Session.class).getUser().getName());

    }

```

