### 외부 호출 (RESTFul)을 위한 ProcessManagerRemote의 역할

간단히 다음과 같은 코드를 통해서 외부에서 들어온 Request에 대해서 프로세스를 실행하는 코드를 확인해 보자

```
/**
* 외부에서 호출하는 Controller
*/
@Controller
@Scope("request")
public class ProcessCallController {

	@Autowired
	ProcessService processService;

	@RequestMapping(value = "/runProcess", method = RequestMethod.POST)
	@ResponseBody
	public String runProcess(@RequestParam Map<String, String> paramMap) throws Exception{

		processService.runProcess(paramMap);
		Map<String, String> returnMap = new HashMap<String, String>();
		returnMap.put("result", "result6");
		String json = new Gson().toJson(returnMap);
		return json;
	}

}

/**
* Service 객체
*/
@Component("processService")
@Scope("request")
public class ProcessService {

    @Autowired
    @Qualifier("processManagerBeanForQueue")
    ProcessManagerRemote pm;  //@Service 로 ProcessService를 선언할 시에는 이 것이 재사용되어 문제가 발생한다.

    @Transactional
    public void runProcess(Map<String, String> paramMap) throws Exception{
//        this.run(paramMap);
//    }
//
//    public void run(Map<String, String> paramMap) throws Exception{
        //ProcessManagerRemote pm = MetaworksRemoteService.getComponent(ProcessManagerRemote.class);
        //tenant setting
        String defId = paramMap.get("defId");
        String userId = paramMap.get("userId");
        String userName = paramMap.get("userName");
        new TenantContext(paramMap.get("tenantId"));

        String initInstId = "";
        ProcessInstance instance = null;
        try {
            initInstId = pm.initializeProcess(defId);
            instance = pm.getProcessInstance(initInstId);
            if("1".equals(paramMap.get("isSim"))) {
                ((EJBProcessInstance)instance).getProcessInstanceDAO().set("isSim", Integer.valueOf(1));
                instance.setName("[Test] "+instance.getName());
            }

            RoleMapping roleMapping = RoleMapping.create();
            roleMapping.setName("Initiator");
            roleMapping.setEndpoint(userId);
            roleMapping.setResourceName(userName);
            roleMapping.fill(instance);
            instance.putRoleMapping(roleMapping);

            EJBProcessInstance ejbProcessInstance = (EJBProcessInstance)instance;
            ejbProcessInstance.getProcessInstanceDAO().set("initEP", "1");

            pm.putRoleMapping(initInstId, roleMapping);
            pm.setLoggedRoleMapping(roleMapping);
            pm.executeProcess(initInstId);
            pm.applyChanges();
        }catch (Exception e){
            e.printStackTrace();
        }
    }
}
``` 

일반적으로 스프링프레임워크에서는 bean을 등록시 singleton 방식으로 객체를 리턴하게 된다.
하지만 흔히 말하는 Singleton Pattern과는 좀 다르다.
어째든 스프링에서 가장 흔하게 사용하는 방식은 Controller에서 어떤 특정 서비스를 제공하는 서비스객체를 Autowired로 빈을 생성해서 사용한다.
서비스객체는 일반적으로 @Service를 사용해 빈을 등록하는데 이 방식이 우리가 흔히 알고 있는 방식이다.

이번 프로젝트에서 이 방식을 이용해서 RESTFul API를 만들면서 발생한 이슈는 저 Service객체가 싱글톤 방식으로 작동을 하면서 넘어온 리퀘스트가 Autowired를 통해 가져온 ProcessManagerRemote에서 큐가 싸이면서 발생한 이슈였다. 

분명 ProcessManagerRemote를 Autowired하고 Qualifier를 통해서 prototype의 특정빈을 삽입했는데도 불구하고 prototype으로 작동하지 않는 문제였다.

processManagerBeanForQueue에 대한 설정은 다음과 같다.

```
/**
* applicationContext.xml의 내용중 일부
*/

	<bean id="processManagerBeanForQueue" class="org.uengine.codi.CodiProcessManagerBean"
		  scope="prototype">
		<property name="managedTransaction" value="true" />
		<property name="autoCloseConnection" value="false" />
		<property name="connectionFactory" ref="springConnectionFactoryForProcessManagerBeanForQueue" />
	</bean>

```

scope를 prototype으로 지정하고 있다. 
기본적으로 이 scope를 특별히 지정하지 않는다면 singleton이 기본값이다.

이 부분은 [참조 URL](http://www.egovframe.go.kr/wiki/doku.php?id=egovframework:rte:fdl:ioc_container:bean_scope)에서 제공하는 설명을 참조하자.


이런 이슈를 방지하기 위해서 Controller에서 @Scope를 통해 리퀘스트 영역으로 설정한다

Service 객체도 @Service가 아닌 @Component로 지정한다. @Component의 경우에는 Scope를 지정할 수 있다.

이렇게 리퀘스트시에만 로직이 돌수 있게 설정해서 관련 이슈를 해결.