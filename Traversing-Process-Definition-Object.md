# 프로세스 정의상에서 내 이전/이후 액티비티 얻어내기

BPMN Object 객체 구조에 따라 다음과 같이 incomingSequenceFlows 와 outgoingSequenceFlows 를 참고하여 이전/이후 액티비티를 참조할 수 있다.

```

    @Override
    protected void executeActivity(final ProcessInstance instance) throws Exception {
        
        for (SequenceFlow sequenceFlow : getIncomingSequenceFlows()){
            Activity prevActivity = sequenceFlow.getSourceActivity();
            
            if(prevActivity instanceof DataInputActivity){
                System.out.println(((DataInputActivity) prevActivity).getOutValue());
            }
        }
        
    }

```