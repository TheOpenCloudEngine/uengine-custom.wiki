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


``` 