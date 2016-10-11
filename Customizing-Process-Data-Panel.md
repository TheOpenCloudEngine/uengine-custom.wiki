# Process Data Input Panel 의 UI 를 변경하는 방법
모든 uEngine5 의 화면들은 metaworks3 프레임워크를 기반으로 통합됩니다. 따라서 기존의 UI를 변경하고 싶을때에도 마찬가지로 변경하고자 하는 컴포넌트의 ejs와 ejs.js 를 override 폴더에 넣어줌으로써 변경을 가할 수 있습니다.

## Overriding EJS 위치 파악하기
Process Data Panel 를 대변하는 자바 객체명을 먼저 chrome 개발자 도구의 element 보기를 통하여 확인합니다:

![](https://scontent-icn1-1.xx.fbcdn.net/t31.0-0/p600x600/14242395_10207840663440136_4169353806023745271_o.jpg)
확인 결과, ProcessVariablePanel.java 이고, 따라서 uengine-custom/src/main/java/org/uengine/kernel/bpmn/face/ProcessVariablePanel.ejs 와 ejs.js 를 만들어서 override 해야 함을 알 수 있다.

## 기존 Data 구조 파악하기
기존 ProcessVariablePanel.java 내에 프로세스 변수 정의 데이터가 어떤 형식으로 존재하는지를 파악하기 위하여 먼저 java 소스코드를 보고 이를 json 의 형태로 리턴할 수 있도록 준비한다. 

```
package org.uengine.kernel.bpmn.face;

...

public class ProcessVariablePanel implements ContextAware {

    List<ProcessVariable> processVariableList = new ArrayList<ProcessVariable>();
    @Face(faceClass=ProcessVariableListFace.class)
        public List<ProcessVariable> getProcessVariableList() {
            return processVariableList;
        }
        public void setProcessVariableList(List<ProcessVariable> processVariableList) {
            this.processVariableList = processVariableList;
        }
}

```

```
{
   __className: "org.uengine.kernel.bpmn.face.ProcessVariablePanel",
   processVariableList: [
      {
         __className: "org.uengine.kernel.ProcessVariable",
         name: "a",
         typeClassName: "java.lang.String"
      },

      {
         __className: "org.uengine.kernel.ProcessVariable",
         name: "b",
         typeClassName: "java.lang.Long"
      }

   ]
}

```

## 변경하고자 하는 UI 를 만들기
본 예제에서는 jqGrid 를 이용하여 column 2개 짜리 (name, type) 입력 UI를 만들고자 한다. 이를 위하여 jqGrid 를 기반한 UI를 위한 ejs 와 ejs.js 를 작성한다.

### ProcessVariablePanel.ejs
```
<table id="listGrid_<%=objectId%>"></table>
<div id="page_<%=objectId%>"></div>	

```

### ProcessVariablePanel.ejs.js
```
var org_uengine_kernel_bpmn_face_ProcessVariablePanel = function(objectId, className){
	
	this.objectId = objectId;
    this.object = mw3.objects[this.objectId];
	
	console.log(this.object);
	
	var processVariableList = this.object.processVariableList.face.elements;
	var data = [];
	
	for(var k=0; k<processVariableList.length; k++) {
		var thisPV = [];
		thisPV[0] = processVariableList[k].value.name;
		thisPV[1] = processVariableList[k].value.typeClassName.value;
		data[k] = thisPV;
	}

	$("#listGrid_"+this.objectId).jqGrid({
	    datatype: "local",
	    url:"/test.do",
	    editurl:'clientArray',
	    data : mydata,
	    rowNum : 10,
	    gridview : true,
	    sortable:true,
	    multiselect:true,
	    sortname:"name",
	    viewrecords:true,
	    height: 250,
	    width:500,
	    colNames: ['name', 'type'],
	    colModel: [{
	        name: 'name',
	        index: 'name',
	        width: '50%',
	        editable: true,
	        editrules:{required:true}},
	    {
	        name: 'type',
	        index: 'type',
	        width: '50%',
	        editable: true,
	        editrules:{required:true},
	        edittype:"select",
	        editoptions:{value:"java.lang.String:java.lang.String;java.lang.Long:java.lang.Long;java.lang.Double:java.lang.Double;org.uengine.social.RoleUser:org.uengine.social.RoleUser"}}
	    ],
	    pager: '#page_'+this.objectId	    
	});
	
	$(window).resize(function() {
		$("#listGrid_"+this.objectId).setGridWidth($(this).width() * .100);
	});
	
	var names = ["name", "type"];
	var mydata = [];

	for (var i = 0; i < processVariableList.length; i++) {
	    mydata[i] = {};
	    for (var j = 0; j < data[i].length; j++) {
	        mydata[i][names[j]] = data[i][j];
	    }
	}
	for (var i = 0; i <= mydata.length; i++) {
	    $("#listGrid_"+this.objectId).jqGrid('addRowData', i + 1, mydata[i]);
	}
	
	$("#listGrid_"+this.objectId).navGrid('#page_'+this.objectId,{edit:false,add:false,del:true});
	$("#listGrid_"+this.objectId).jqGrid('inlineNav','#page_'+this.objectId);
};

```


## UI 에서 생선된 javascript object 를 서버로 전달하기

### ProcessVariablePanel.ejs.js 의 getValue overriding
```
org_uengine_kernel_bpmn_face_ProcessVariablePanel.prototype.getValue = function() {

	var gridData = $("#listGrid_"+this.objectId).jqGrid('getGridParam','data');
	this.object = {
	      __className: "org.uengine.kernel.bpmn.face.ProcessVariablePanel",
	      processVariableList: null
	}
	
	var objectFace = {
			__className: "org.metaworks.FaceWrapped",
			face:null
	}
	
	objectFace.faceClass = "org.uengine.kernel.bpmn.face.ProcessVariableListFace";
	
	
	var listFace = {
			__className: "org.uengine.kernel.bpmn.face.ProcessVariableListFace",
			elements:[]
			
	}
	
	listFace.className = "org.uengine.kernel.ProcessVariable";
	
	
	for(var i=0;  i<gridData.length; i++){
		listFace.elements[i] = {
			   __className: "org.metaworks.model.MetaworksElement",
			   value:null
		}
		
		listFace.elements[i].value = {
				__className: "org.uengine.kernel.ProcessVariable",
		}
		
		listFace.elements[i].value.name = gridData[i].name;
		listFace.elements[i].value.typeClassName=gridData[i].type;
	}
	
	objectFace.face = listFace;
	
	this.object.processVariableList = objectFace;
	
	return this.object;
};
```