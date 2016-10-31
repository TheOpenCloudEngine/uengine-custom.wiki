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