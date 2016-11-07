# 액티비티 타입 입력 UI 커스터마이징 방법

## DataInputActivity.java
```
package com.abc.activitytype;

public class DataInputActivity extends DefaultActivity {

    public DataInputActivity() {
        super();
        setName("Data Input");
    }

    String inputTable;
        public String getInputTable() { return inputTable; }
        public void setInputTable(String inputTable) { this.inputTable = inputTable; }
}
```

## DataInputActivity.ejs
```
<div class="form-group">
    <label for="Input Table">Input Table:</label>
    <input type="text" class="form-control" id="InputTable" value="<%=value.inputTable%>">
</div>
```

## DataInputActivity.ejs.js
```
var com_abc_activitytype_DataInputActivity = function(objectId, className){
    this.object = mw3.objects[objectId];        //when the value comes from server.

   
//    $("#InputTable").bind('change', function(){
//         $.ajax('/analysis/' + $("#InputTable").val() + '/fields', function(){}, function(){...});
//     });
}


com_abc_activitytype_DataInputActivity.prototype.getValue = function(){  //when the value goes to server.
    this.object.inputTable = $("#InputTable").val();

    return this.object;
}
```