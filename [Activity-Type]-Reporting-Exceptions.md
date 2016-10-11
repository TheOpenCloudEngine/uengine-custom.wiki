Error 를 표시하기 위해서는 log 에 남기는 방법으로 instance.addDebugInfo(...) 를 사용하고, 모니터링 상에서 X 표시를 뿌려주기 위하여 error 를 throw 해준다.

```
    @Override
    protected void executeActivity(final ProcessInstance instance) throws Exception {

        boolean error = true;

        if(true){            
            instance.addDebugInfo("[Error] detailed error logs");
            
            throw new Exception("Exception contents");
        }

    }
```