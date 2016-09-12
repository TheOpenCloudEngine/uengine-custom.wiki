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

2. RoleMapping의 이름은 'UserInfo'라는 키값으로 설정했지만 이 값은 'Initiator'나 다른 이름으로 줄 수 있다.

#Activity에서 다음과 같이 사용할 수 있다.
```
   @Override
    public void runTask() throws Exception {

        RoleMapping userInfo = instance.getRoleMapping("UserInfo");
        System.out.println("User name " + userInfo.getResourceName());
        System.out.println("User userId " + userInfo.getEndpoint());
        System.out.println("User email " + userInfo.getEmailAddress());
        System.out.println("User locale " + userInfo.getLocale());

}
```
