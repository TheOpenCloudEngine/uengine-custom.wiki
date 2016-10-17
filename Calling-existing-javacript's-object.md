### log out 시키기 스크립트
왼쪽 상단 객체를 디버거에서 찾은 후, 찾은 객체의 ServiceMethod 를 다음과 같이 자바스크립트에서 호출할 수 있다. 

```
mw3.getAutowiredObject("org.uengine.codi.mw3.admin.TopPanel").loginUser.logout()
```