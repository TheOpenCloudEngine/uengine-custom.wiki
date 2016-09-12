#InitiatorSettingActivityFilter

```
package org.uengine.components.activityfilters;

import org.metaworks.dwr.MetaworksRemoteService;
import org.uengine.codi.mw3.model.Session;
import org.uengine.kernel.*;

import java.io.Serializable;

/**
 * @author Jinyoung Jang
 */
public class InitiatorSettingActivityFilter implements ActivityFilter, Serializable {

    private static final long serialVersionUID = org.uengine.kernel.GlobalContext.SERIALIZATION_UID;

    @Override
    public void beforeExecute(Activity activity, ProcessInstance instance) throws Exception {

        RoleMapping roleMapping = RoleMapping.create();
        roleMapping.setName("UserInfo");
        roleMapping.setEndpoint(MetaworksRemoteService.getComponent(Session.class).getUser().getUserId());
        roleMapping.setResourceName(MetaworksRemoteService.getComponent(Session.class).getUser().getName());
        roleMapping.setEmailAddress(MetaworksRemoteService.getComponent(Session.class).getUser().getEmail());
        roleMapping.setLocale(MetaworksRemoteService.getComponent(Session.class).getEmployee().getLocale());
        instance.putRoleMapping(roleMapping);

    };

    @Override
    public void afterExecute(Activity activity, final ProcessInstance instance) throws Exception {}

    @Override
    public void afterComplete(Activity activity, ProcessInstance instance) throws Exception{};

    @Override
    public void onPropertyChange(Activity activity, ProcessInstance instance, String propertyName, Object changedValue) throws Exception{};

    @Override
    public void onDeploy(ProcessDefinition processDefinition) throws Exception{};

}
```

1. Activity에서 해당 RoleMapping을 Instance로부터 꺼내 사용하기 위해서 beforeExcute에서 RoleMapping을 생성하고 MetaworksRemoteService.getComponent(Session.class)을 통해 원하는 정보를 RoleMapping객체에 밀어넣는다.

