# ActivityFilter

## ActivityFilter Life Cycle

### beforeExecute

프로세스가 단계별로 시작되기 전에 실행된다. 


### afterExecute

프로세스가 단계별로 완료된 이후에 실행된다.

### afterComplete

액티비티가 완료되는 시점에 실행된다.

## Sample ActivityFilter Example For Life Cycle

```
package com.abc.filters;

import java.io.Serializable;

import org.apache.log4j.Logger;
import org.uengine.kernel.Activity;
import org.uengine.kernel.ActivityFilter;
import org.uengine.kernel.ProcessDefinition;
import org.uengine.kernel.ProcessInstance;

public class TestActivityFilter implements ActivityFilter, Serializable {

    private static final long serialVersionUID = org.uengine.kernel.GlobalContext.SERIALIZATION_UID;
    
	@Override
	public void afterComplete(Activity activity, ProcessInstance instance) throws Exception {

		System.out.println("afterComplete Activity Info " + activity.getTracingTag());

	}

	@Override
	public void afterExecute(Activity activity, ProcessInstance instance) throws Exception {
		
		System.out.println("AfterExecute Activity Info " + activity.getTracingTag());
		
	}

	@Override
	public void beforeExecute(Activity activity, ProcessInstance instance) throws Exception {

		System.out.println("beforeExecute Activity Info " + activity.getTracingTag());

	}
}

```
해당 Test Activity를 통해서 Activity의 Life Cycle을 확인하는 예제 코드이다.
결과는 다음과 같이 나타난다.

1. beforeExecute Activity Info activity TracingTag
2. afterComplete Activity Info activity TracingTag
3. AfterExecute Activity Info activity TracingTag

## ActivityFilter를 활용한 비지니스 로직

```
package org.uengine.components.activityfilters;

import org.uengine.kernel.Activity;
import org.uengine.kernel.ActivityFilter;
import org.uengine.kernel.ProcessDefinition;
import org.uengine.kernel.ProcessInstance;

import java.io.Serializable;

/**
 * @author Jinyoung Jang
 */
public class JobIdCreationActivityFilter implements ActivityFilter, Serializable {

    private static final long serialVersionUID = org.uengine.kernel.GlobalContext.SERIALIZATION_UID;

    @Override
    public void beforeExecute(Activity activity, ProcessInstance instance) throws Exception {};

    public void afterExecute(Activity activity, final ProcessInstance instance)
            throws Exception {

        /**
         * 선행조건
         *  - 모델링 단계에서 프로세스변수를 세팅해야 한다. key값을 jobId로 설정했다는 가정하에 다음과 같이 비지니스 로직을 작성할 수 있다.
         *
         * 1. 인스턴스로부터 jobId를 찾는다.
         * 2. 없으면 activity로부터 넘겨받은 어떤 특정 값으로 jobId를 생성한다.
         * 3. 생성한 jobId를 인스턴스 변수에 설정한다.
         *
         */

        /* 1. 인스턴스로부터 jobId를 찾는다. */
        String jobId = (String) instance.get("", "jobId");

        /* jobId체크 포인트 */
        if(jobId != null) {
            /* 2. 없으면 activity로부터 넘겨받은 어떤 특정 값으로 jobId를 생성한다. */
            String specialIdFromActivity = (String)instance.getProperty(activity.getTracingTag(), "specialIdFromActivity");
            /* jobId 생성한다 */
            jobId = specialIdFromActivity;

             /* 3. 생성한 jobId를 인스턴스 변수에 설정한다. */
            instance.set("", "jobId", jobId);

            /**
             * instance.get("", "jobId")를 통해서 각각의 액티비티에서 해당 jobId를 가져올 수 있다.
             */
        }

    }

    @Override
    public void afterComplete(Activity activity, ProcessInstance instance) throws Exception{};

```

## Activity Filter Configuration
Activity Filter를 만들면 uengine.properties에 해당 액티비티를 설정해야 한다.
만일 uengine.properties에 설정이 없다면 내부적으로는 기본적으로 org.uengine.components.activityfilters.InstanceDataAppendingActivityFilter가 실행된다.

새로 만든 Activity Filter는 다음과 같이 설정한다.

```
##########  activity filters ##########
defaultactivityfilters=org.uengine.components.activityfilters.InstanceDataAppendingActivityFilter,org.uengine.components.activityfilters.JobIdCreationActivityFilter

```

특정 작업을 하는 Activity Filter가 필요하다면 구분자 ','를 이용해서 설정을 하게 되면 순차적으로 Activity Filter를 태운다.
