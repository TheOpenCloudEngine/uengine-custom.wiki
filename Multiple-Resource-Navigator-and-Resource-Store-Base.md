# Introduction
Workbench 화면에 하나 이상의 ResourceNavigator 를 두는 방법에 대하여 서술한다.


예시에서는 TemplateExplorer 라는 추가된 Navigator 가 존재하는데, "codi" 라고 하는 base directory 에 프로세스 정의를 저장하는 것이 아니라, "template" 이라고 하는 별도의 공간에 프로세스 정의들이 저장될 수 있도록 한다. 

아래는 TemplateExplorer 의 구성이다:

* AnalysisProcessAdminWorkbench

```
public class AnalysisProcessAdminWorkbench extends Workbench {


    public AnalysisProcessAdminWorkbench() {

        super(new SubjectExplorer());
        setTemplateExplorer(new TemplateExplorer());
...
    }

    TemplateExplorer templateExplorer;
        public TemplateExplorer getTemplateExplorer() {
            return templateExplorer;
        }
        public void setTemplateExplorer(TemplateExplorer templateExplorer) {
            this.templateExplorer = templateExplorer;
        }

}

```

* TemplateExplorer
TemplateExplorer 의 Root folder 는 getAppName 을 통하여 지정된다. 이를 오버라이드 하여 "template" 폴더를 리턴하게 하였으므로, template 이하에 리소스가 담기게 되는 새로운 explorer 를 설치하게 된다.

```
package com.abc.modeler;

import org.uengine.processadmin.ProcessAdminResourceNavigator;

/**
 * Created by jjy on 2016. 10. 23..
 */
public class TemplateExplorer extends ProcessAdminResourceNavigator {

    @Override
    protected String getAppName(){
        return "template";
    }


}
```


# EditorPanel Refresh
EditorPanel에 의하여 리프래스 될 때에 EditorPanel 과 Resource Navigator 는 refresh 관계에 있기 때문에 EditorPanel을 커스터마이징 해야 할 요건이 있다.
다음은 EditorPanel 이 save, delete, rename 등을 수행한 후, 어떤 ResourceNavigator 를 리프래시 하여 리턴할 것인지를 오버라이드 해주는 예시이다. 
TemplateExplorer 내에 생성된 리소스가 리프래시 된 경우에 대하여 TemplateExplorer 가 리턴될 수 있도록 커스터마이징 한 예이다. 

```
package com.abc.modeler;

import org.springframework.context.annotation.Scope;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import org.uengine.modeling.resource.ResourceNavigator;
import org.uengine.processadmin.ProcessAdminEditorPanel;
import org.uengine.processadmin.ProcessAdminResourceNavigator;

/**
 * Created by jjy on 2016. 10. 23..
 */
@Component
@Scope("prototype")
@Order(4) //makes it used.
public class AnalysisEditorPanel extends ProcessAdminEditorPanel {
    @Override
    protected ResourceNavigator refreshNavigator(String appName) {

        if("codi".equals(appName)){
            return new ProcessAdminResourceNavigator();
        }else if("template".equals(appName)){
            return new TemplateExplorer();
        }

        return super.refreshNavigator(appName);
    }
}
```

