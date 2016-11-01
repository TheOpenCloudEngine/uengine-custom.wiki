```
package org.uengine.modeling.resource.resources;

import com.abc.portal.FileRenamer;
import org.metaworks.annotation.ServiceMethod;
import org.metaworks.dwr.MetaworksRemoteService;
import org.metaworks.widget.ModalWindow;
import org.uengine.kernel.ProcessDefinition;
import org.uengine.kernel.ProcessVariable;
import org.uengine.modeling.resource.resources.ProcessResource;
import org.uengine.util.UEngineUtil;

import java.io.IOException;

/**
 * Created by jjy on 2016. 10. 10..
 */
public class ModelResource extends ProcessResource{

    @ServiceMethod(payload = {"path", "newName"}, target=ServiceMethod.TARGET_NONE)
    public void rename(){
        rename(getNewName());
    }

    String newName;
        public String getNewName() {
            return newName;
        }
        public void setNewName(String newName) {
            this.newName = newName;
        }

    @Override
    @ServiceMethod(target=ServiceMethod.TARGET_NONE)
    public void delete() throws IOException {
        super.delete();
    }

    @Override
    public Object load() throws Exception {
        return super.load();
    }

    @Override
    public void save(Object editingObject) throws Exception {

        ProcessDefinition processDefinition = (ProcessDefinition) editingObject;

        String jobIdVarName = "$JOB_ID";
        boolean jobIdExists = false;
        for(ProcessVariable processVariable : processDefinition.getProcessVariables()){
            if(jobIdVarName.equals(processVariable.getName())){
                jobIdExists = true;
                break;
            }
        }

        ProcessVariable jobIdPV = ProcessVariable.forName(jobIdVarName);
        jobIdPV.setGlobal(true);
        jobIdPV.setType(String.class);

        if(!jobIdExists){
            processDefinition.setProcessVariables((ProcessVariable[]) UEngineUtil.addArrayElement(processDefinition.getProcessVariables(), jobIdPV));
        }

        super.save(editingObject);
    }
}

```