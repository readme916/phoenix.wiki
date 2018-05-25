一个例子：

``` 
@Service
public class ExampleService implements IEntityService {

	//保证bean创建顺序，没实际用处
	@Autowired
	private InitService initService;
	
	public HTTPResponse list(GetMethodWrapper getMethodWrapper , HTTPResponse response){
		List<Map> list = (List)((Map)response.getData()).get("rows");
		System.out.println("返回之前，处理一波结果");
//		throw new OutsideRuntimeException(122,"测试");
		return response;
	}
	public HTTPResponse detail(GetMethodWrapper getMethodWrapper , HTTPResponse response){
		Map map = (Map)response.getData();
		System.out.println("返回之前，处理一波结果");
		return response;
	}
	public HTTPResponse group(GetMethodWrapper getMethodWrapper , HTTPResponse response){
		Map map = (Map)((Map)response.getData()).get("rows");
		System.out.println("返回之前，处理一波结果");
//		throw new OutsideRuntimeException(122,"测试");
		return response;
	}	
	
	//最好不要修改oldInstance
	public void update(PostMethodWrapper postMethodWrapper, Object postBody, Object oldInstance){
		Example post = (Example)postBody;
		Example old = (Example)oldInstance;
//		post.setText("kkkkkkkkkkkkkkkkkkkkkkkk");
		System.out.println("根据old的实体和业务逻辑，改变postObject后,包括其他数据库操作");
	}
	
	//最好不要修改oldInstance
	public void create(PostMethodWrapper postMethodWrapper, Object postBody, Object oldInstance){
		Example post = (Example)postBody;
//		Example old = null;
//		post.setText("kkkkkkkkkkkkkkkkkkkkkkkk");
		System.out.println("根据old的实体和业务逻辑，改变postObject后,包括其他数据库操作");
	}

	//最好不要修改oldInstance
	public void fly(PostMethodWrapper postMethodWrapper, Object postBody, Object oldInstance){
		Example post = (Example)postBody;
//		Example old = null;
//		post.setText("kkkkkkkkkkkkkkkkkkkkkkkk");
		System.out.println("根据old的实体和业务逻辑，改变postObject后,包括其他数据库操作");
	}
	@Override
	@PostConstruct
	public void registerService() {
		initService.getStructure("example").setEntityService(this);
		
	}
}
``` 
第二个列子，见MessageService