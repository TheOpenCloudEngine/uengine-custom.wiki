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

### Concept
Activity가 수행되고 받은 유니크한 값을 'jobId'로 설정하고 BPM이 수행될 때마다 해당 'jobId'를 Activity 단계별로 넘겨 받아 특정한 작업을 수행한다. 결국 모든 Activity에서 프로세스 변수인 'jobId'를 접근하는 컨셉이다. 

1. 모델링을 할 때 jobId를 프로세스 변수로 설정한다.
2. 단계별 afterExceute 시점에 인스턴스에 존재하는 프로세스 변수 'jobId'의 값을 체크한다.
3. 없다면 Activity로부터 jobId에 생성할 특정 값을 넘겨받고 유니크한 값을 생성한 이후 프로세스 변수 'jobId'에 값을 세팅한다.
4. 이후 단계별 Activity마다 프로세스 변수 'jobId'에 접근해 값을 가져오고 원하는 비지니스 로직을 태운다.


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
            /* 2. 없으면 activity로부터 넘겨받은 어떤 특정 값으로 jobId를 생성한다. 
                  이 예제에서는 activity로 넘겨받는 키 값은 "specialIdFromActivity"라고 가정한다.
            */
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
defaultactivityfilters=org.uengine.components.activityfilters.InstanceDataAppendingActivityFilter,org.uengine.components.activityfilters.JobIdCreationActivityFilter,com.abc.filters.TestActivityFilter


```

특정 작업을 하는 Activity Filter가 더 필요하다면 위와 같이 구분자 ','를 이용해서 설정을 하게 되면 순차적으로 Activity Filter를 태운다.
