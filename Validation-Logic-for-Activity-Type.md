put the validation logic into the 'validate' method by overriding it.


```
package com.abc.activitytype;

public class DataInputActivity extends DefaultActivity {

    public DataInputActivity() {
        super();
        setName("Data Input");
    }

    String inputValue;
        public String getInputValue() { return inputValue; }
        public void setInputValue(String inputValue) { this.inputValue = inputValue; }

    @Override
    public ValidationContext validate(Map options) {

        ValidationContext validationContext =  super.validate(options);

        if(!UEngineUtil.isNotEmpty(getInputValue())){
            validationContext.addWarning("입력 값은 필수값입니다.");
        }

        return validationContext;
    }


}


```

![](https://scontent-icn1-1.xx.fbcdn.net/t31.0-8/14258126_10207832483235636_3850461125493144203_o.jpg)