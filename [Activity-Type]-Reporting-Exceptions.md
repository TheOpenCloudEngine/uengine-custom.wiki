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

## 모니터링 화면에의 표시

![](https://scontent-icn1-1.xx.fbcdn.net/t31.0-8/s960x960/14633655_10208099042859460_2197095127425590530_o.jpg)

