Override suspend, stop, resume method of your custom activity and add your event signaling code there.

```

public class DataInputActivity extends DefaultActivity {

...
    @Override
    public void suspend(ProcessInstance instance) throws Exception {
        stop(instance);
    }

    @Override
    public void stop(ProcessInstance instance, String status) throws Exception {
        super.stop(instance, status);
        
        
        //logic for signaling stop to the job
        // blah blah....
        
        
    }
}

```