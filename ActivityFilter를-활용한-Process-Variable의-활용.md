# ActivityFilter

## ActivityFilter Life Cycle

### beforeExecute

프로세스가 시작되기 전에 실행된다. 


### afterExecute

프로세스가 완료된 이후에 실행된다.

### afterComplete

액티비티가 완료되는 시점에 실행된다.

## Sample ActivityFilter Example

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