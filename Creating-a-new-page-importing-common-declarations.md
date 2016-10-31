## mw3_commons.jsp 와 index.jsp, resource-editor.jsp

To reuse the javascripts importations, style sheets, basic page settings, javascript declarations, mw3_commons.jsp separates that declarations, so users just import the mw3_commons.jsp in the starting of pages and declare loadMetaworksObject() javascript object, then, mw3_commons.jsp will call back that function.

### Structure of mw3_commons.jsp
```
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:fb="http://ogp.me/ns/fb#" xml:lang="en" lang="en">

<head>

    <!— javascript importations -->
    <script type="text/javascript" src="scripts/jquery/jquery-1.7.2.min.js"></script>
    …

    <!-- metaworks for ejs engine -->
    <script type="text/javascript" src="scripts/ejs/ejs.js"></script>
    <script type="text/javascript" src="scripts/ejs/ejs_debugger.js"></script>
    <script type="text/javascript" src="scripts/ejs/view.js"></script>

    <!-- metaworks engine -->
    <script type='text/javascript' src='dwr/engine.js'></script>
    <script type='text/javascript' src='dwr/util.js'></script>
    <script type='text/javascript' src='dwr/interface/Metaworks.js'></script>
    <script type="text/javascript" src="dwr/metaworks/scripts/metaworks.js"></script>

    <!-- css declarations -->
    <link rel="stylesheet" type="text/css" href="style/themes/droppable_layout.css" />
...

    <script type="text/javascript">

       … basic javascript function declarations ...
        
        $(document).ready(function() {

            mw3.setWhen(mw3.WHEN_VIEW);

            … some overriding metaworks3 functions ...
            Metaworks3.prototype.endLoading = function(objId){
                $('body>#loading_div_' + objId).remove();
            };


            loadMetaworksObject();    // mw3_commons callback for each customized pages

            mw3.onLoadFaceHelperScript();
        });
    </script>
</head>

<body onload="dwr.engine.setActiveReverseAjax(true);">
<div class="error_div"></div>
</body>
</html>
```

## index.jsp
```
<%@include file="mw3_common.jsp" %>

<script>

   function loadMetaworksObject(){


      var type = request.getParameter('type');
      if(type == 'runner'){
         var projectId = request.getParameter('projectId');
         var className = request.getParameter('className');

         var runner = new MetaworksObject({
            __className : "org.uengine.codi.mw3.Runner",
            projectId : projectId,
            className : className
         }, 'body');

         runner.run();

      }else if(type == 'SSOLogin'){
         mw3.setWhen(mw3.WHEN_EDIT);
         mw3.setHow('login');
         mw3.setWhere(mw3.WHERE_EVER);
         var ssoService = request.getParameter("service")!=null?request.getParameter("service"):"";
         var startcodi = new MetaworksObject({
            __className : "org.uengine.codi.mw3.StartCodi",
            key : "loader",
            ssoService: ssoService
         }, 'body');
      }else{
         var startcodi = new MetaworksObject({
            __className : "org.uengine.codi.mw3.StartCodi",
            key : 'loader'
         }, 'body');
      }


   }


</script>

```


## When you need to create any other pages 

### Example - resource-editor.jsp
```
<%@include file="mw3_common.jsp" %>

<script>

    function loadMetaworksObject(){

        var resourcePath = request.getParameter('resourcePath');
        var accessToken = request.getParameter('accessToken');

        new MetaworksObject({
            __className : "com.abc.portal.ABCStarter",
            key : 'loader',
            resourcePath: resourcePath,
            accessToken: accessToken,
            defaultLoadingResourcePath: resourcePath
        }, 'body');

    }

</script>
```


So, once you add any javascript, css, function declarations to the mw3_commons.jsp, all the pages importing mw3_commons.jsp will be affected, you don’t have to add that for every pages.

## 적용사례

별도 탭(브라우저 윈도우) 으로 새로운 프로세스 디자이너 열기

### ProcessResource.java 에 우클릭으로 새로운 윈도우로 페이지 뛰우기
ToBlank 는 새로운 탭을 열어서 resource-editor.jsp 를 호출한다. resource-editor.jsp는 기존의 index.jsp에서 호출하던 StartCodi 를 확장하여 시작과 동시에 resourcePath 에 전달된 리소스를 바로 열도록 처리한다.
```
public class ProcessResource extends DefaultResource {
...
@ServiceMethod(target=ServiceMethodContext.TARGET_APPEND, inContextMenu = true, callByContent = true)
public void openInNewWindow(){
    MetaworksRemoteService.wrapReturn(new ToBlank("resource-editor.jsp?resourcePath=" + getPath() + "&accessToken=" + session.getEmployee().getEmail()));
}

}
```

### resource-editor.jsp 

resource-editor.jsp는 기존의 index.jsp에서 호출하던 StartCodi 를 확장하여 시작과 동시에 resourcePath 에 전달된 리소스를 바로 열도록 처리한다. 이를 위해서 ABCStarter (extends StartCodi) 를 만들어서 TransactionContext 의 shared value 로 defaultLoadingResourcePath 라는 key 로 넘긴다.

```
<%@include file="mw3_common.jsp" %>

<script>

    function loadMetaworksObject(){

        var resourcePath = request.getParameter('resourcePath');
        var accessToken = request.getParameter('accessToken');

        new MetaworksObject({
            __className : "com.abc.portal.ABCStarter",
            key : 'loader',
            resourcePath: resourcePath,
            accessToken: accessToken,
            defaultLoadingResourcePath: resourcePath
        }, 'body');

    }

</script>

```

### ABCStarter.java

```
public class ABCStarter extends StartCodi{

    String defaultLoadingResourcePath;

        public String getDefaultLoadingResourcePath() {
            return defaultLoadingResourcePath;
        }

        public void setDefaultLoadingResourcePath(String defaultLoadingResourcePath) {
            this.defaultLoadingResourcePath = defaultLoadingResourcePath;
        }


    @Override
    @ServiceMethod(payload={"key","lastVisitPage", "lastVisitValue", "ssoService", "defaultLoadingResourcePath"}, target= ServiceMethodContext.TARGET_APPEND)
    public Object load() throws Exception {
        if(getDefaultLoadingResourcePath()!=null){
            TransactionContext.getThreadLocalInstance().setSharedContext("defaultLoadingResourcePath", getDefaultLoadingResourcePath());
        }

        return super.load();
    }

    @Override
    public Object[] login() throws Exception {
        if(getDefaultLoadingResourcePath()!=null){
            TransactionContext.getThreadLocalInstance().setSharedContext("defaultLoadingResourcePath", getDefaultLoadingResourcePath());
        }

        return super.login();
    }
}
```


### AnalysisProcessAdminWorkbench.java

```
package com.abc.modeler;

...

public class AnalysisProcessAdminWorkbench extends Workbench {


    public AnalysisProcessAdminWorkbench() throws Exception {

        super(new SubjectExplorer());

   …   
        String defaultLoadingResourcePath = (String) TransactionContext.getThreadLocalInstance().getSharedContext("defaultLoadingResourcePath");

        if(defaultLoadingResourcePath!=null){
            setDefaultLoadingResource(defaultLoadingResourcePath);
            //setEditorPanel(defaultLoadingResource._newAndOpen(false));
        }else{
    …
        }


    }


    String defaultLoadingResource;
        public String getDefaultLoadingResource() {
            return defaultLoadingResource;
        }
        public void setDefaultLoadingResource(String defaultLoadingResource) {
            this.defaultLoadingResource = defaultLoadingResource;
        }


    @ServiceMethod(onLoad = true, target= ServiceMethodContext.TARGET_POPUP, payload = "defaultLoadingResource")
    @Available(condition = "defaultLoadingResource != null”)   // defaultLoadingResource 가 존재할때만 onLoad 처리된다.

    public void loadDefaultResource() throws Exception {
        DefaultResource defaultLoadingResource = (DefaultResource) DefaultResource.createResource(getDefaultLoadingResource());

        defaultLoadingResource._newAndOpen(false);
    }

}
```

### 열려진 Resource 명으로 window title 변경하기
AnalysisEditorPanel.ejs.js 를 변경하여 window.title 에 값을 넣도록 처리한다. 

```
var com_abc_modeler_AnalysisEditorPanel = function(objectId, className){
    org_uengine_essencia_portal_EssenciaEditorPanel.apply(this, new Array(objectId, className)); //equals to super(objectId, className) in java

    var object = mw3.objects[objectId];

    if(object.resourcePath){
//        document.title = "[" + object.resourcePath + "]";
        document.title = "[" + object.resourceName + "] - Codi";
    }

}
extend(com_abc_modeler_AnalysisEditorPanel, "org_uengine_essencia_portal_EssenciaEditorPanel");  //equals to extends in java
```

물론, AnalysisEditorPanel.ejs 도 만들어 주어야 한다:
```
<%=include('dwr/metaworks/org/uengine/essencia/portal/EssenciaEditorPanel.ejs')%>
```