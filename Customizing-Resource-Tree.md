리소스트리의 변경을 위한 준비

```

```

변경한 리소스트리

# SubjectExplorer.ejs.js
```
var treeIdSub       = "";
var inputId      = "";
var selectedNode = null;
var prefixUserId = "";
var thisObjectId = null;
var originObjectId = null;

var com_abc_modeler_SubjectExplorer = function(objectId, className) {
	debugger;
	/*
	// test code ///////////////////////////////////////////////////////////////////////
	if (thisObjectId == null) {
		thisObjectId = objectId;
		originObjectId = objectId;
	} else {
//		objectId = thisObjectId;
	}		
	////////////////////////////////////////////////////////////////////////////////////
	*/
	treeIdSub  = '#jstreeSub_' + objectId;
//	treeIdSub  = '#jstreeSub_' + originObjectId;
	inputId = '#ipt_' + objectId;	
	prefixUserId = getUserIdAddPrefix(getUserId());		// prefix + userid 를 만든다. 	
//	console.log(">>>>> [ID Prefix] %s\n", prefixUserId);
	
	this.objectId    = objectId;
	this.className   = className;
	this.object      = mw3.objects[this.objectId];
	this.objectDivId = mw3._getObjectDivId(this.objectId);
	this.objectDiv   = $('#' + this.objectDivId);	
	this.objectDiv.css({'height': '100%'});
	
	thisObjectId = objectId;
				
//	var child    = this.objectDiv.parent().parent().children();
//	var interval = setInterval(function() { child.css({'height': '45%'}); }, 1000);
//	this.objectDiv.on("remove", function () { clearInterval(interval); });		
	
	if ($(treeIdSub).jstree(true)) {
		$(treeIdSub).jstree(true).destroy();
	}
		
	$(treeIdSub).jstree({		
		core    : {"open_parents"   : true,
			       "load_open"      : true, 
			       "animation"      : 1,
		           "check_callback" : true/*,
		           "themes"         : { "stripes" : true }*/ },
		plugins : [ "contextmenu", "search", "state", "types", "wholerow" ],
        types   : { 'file' : { 'icon': 'jstree-icon jstree-file' } },
        search  : { show_only_matches : true },
		contextmenu : { items : createSubjectExplorerContextMenu }
	})
	.bind("select_node.jstree", function(evt, data) { selectedNode = data.node; })
	.bind("dblclick.jstree",    function(evt)       { if (selectedNode.original.nodetype == "process") openItem(selectedNode); });
	
	createJsTree(this.object);
}

function createJsTree(obj) {
	$(treeIdSub).jstree(true).refresh();
	
	var node = $(treeIdSub).jstree(true).create_node("#", { nodetype : obj.root.type, path : obj.root.path, text : "SK 하이닉스" }, 'last');
	
	var children =  obj.root.children;
	for (var idx in children) {
		addFolderNode(node, children[idx]);
	}

	$(treeIdSub).jstree(true).open_all(node);
}

function addFolderNode(node, data) {
	if (data.type == "folder") {
		var p_node = $(treeIdSub).jstree(true).create_node(node, { nodetype : data.type, path : data.path, text : data.displayName }, 'last');
		
		var child = data.children;
		for (var idx in child) {
			if (child[idx].type == "folder") {
				addFolderNode(p_node, child[idx]);
			} else {
				addFileNode(p_node, child[idx]);
			}			
		}	 
	} else{
		addFileNode(node, data);
	}
}

function addFileNode(node, data) {
	$(treeIdSub).jstree(true).create_node(node, { nodetype : data.type, path : data.path, text : data.displayName, type : "file" }, 'last');	
}

function createSubjectExplorerContextMenu($node) {
//	debugger;	
	var tree = $(treeIdSub).jstree(true);
	
	// TODO: [ysJeong] 다국어 적용 필요
	var items = { 
			Refresh			: { separator_before: false, separator_after: false, label: "새로 고침",		action: function (obj) { refreshTree($node); } },
			Open			: { separator_before: false, separator_after: false, label: "열기",   		action: function (obj) { openItem($node); } },
			Import			: { separator_before: false, separator_after: false, label: "가져오기",   		action: function (obj) { importItem($node); } },
			NewProcess		: { separator_before: false, separator_after: false, label: "새프로세스 생성",   	action: function (obj) { newProcess($node); } },
			NewFolder		: { separator_before: false, separator_after: false, label: "새폴더 생성",  		action: function (obj) { newFolder($node); } },			
			CopyAs			: { separator_before: false, separator_after: false, label: "복제",   		action: function (obj) { copyAsItem($node); } },
			Rename			: { separator_before: false, separator_after: false, label: "이름변경",   		action: function (obj) { renameItem($node); } },
			Delete			: { separator_before: false, separator_after: false, label: "삭제",   		action: function (obj) { deleteItem($node); } },
			Publish			: { separator_before: false, separator_after: false, label: "배포",   		action: function (obj) { publishItem($node); }  },
			Restore			: { separator_before: false, separator_after: false, label: "복원",   		action: function (obj) { restoreItem($node); } },
			Share			: { separator_before: false, separator_after: false, label: "공유",   		action: function (obj) { shareItem($node); } },
			Simulate		: { separator_before: false, separator_after: false, label: "실행",   		action: function (obj) { simulateItem($node); } },
			VersionManager	: { separator_before: false, separator_after: false, label: "버전정보",   		action: function (obj) { versionManager($node); } }
	};

	// TODO: [ysJeong] node type에 따른 메뉴 항목 정리 필요	
	if (typeof $node.original != "undefined" && $node.original != null) {	  
		switch ($node.original.nodetype) {	  
			case "root":
			case "folder":				
				delete items.Simulate;
				delete items.Open;
				break;
			  
			case "process":
				delete items.Refresh;
				delete items.Import;
				delete items.NewProcess;
				delete items.NewFolder;
				delete items.VersionManager;
				break;		
		}
	}	

	return items;
}

function refreshTree(node) {
	debugger;	
//	$(treeIdSub).jstree(true).refresh();
//	mw3Object.reload();
	mw3.objects[thisObjectId].refresh();
//	createJsTree(mw3.objects[thisObjectId]);
}

function openItem(node) {
//	debugger;	
	if (node.original.nodetype == "process") {
		var resource = new MetaworksObject({
			__className : "org.uengine.modeling.resource.resources.ProcessResource",
			path: node.original.path
		}, 'body');
			
		resource.open();		
	}	
}

function importItem(node) {
	debugger;
	if (node.original.nodetype == "root" || node.original.nodetype == "folder") {
		var resource = new MetaworksObject({
			__className : "org.uengine.essencia.portal.EssenciaProcessAdminContainerResource",
			path: node.original.path
		}, 'body');
			
		resource.importResource();		
	}
}

function newProcess(node) { 
//	debugger;
	if (node.original.nodetype == "root" || node.original.nodetype == "folder") {
		var resource = new MetaworksObject({
			__className : "org.uengine.essencia.portal.EssenciaProcessAdminContainerResource",
			path: node.original.path
		}, 'body');
			
		resource.newProcess();		
	}
}

function newFolder(node) { 
//	debugger;
	if (node.original.nodetype == "root" || node.original.nodetype == "folder") {
		var resource = new MetaworksObject({
			__className : "org.uengine.essencia.portal.EssenciaProcessAdminContainerResource",
			path: node.original.path
		}, 'body');
			
		resource.openNewFolderPopup();		
	}
}

function copyAsItem(node) { 
}

function renameItem(node) { 
}

function deleteItem(node) { 
	debugger;
	
	// TODO: [ysJeong] 다국어 확인 필요
	var msg = node.original.text;	
	msg += (node.original.nodetype == "folder") ? 
		"의 하위 폴더 및 파일이 모두 삭제됩니다. 삭제 하시겠습니까?" : "를 삭제 하시겠습니까?";
	
	var ret = confirm(msg);
	
	if (ret) {
		var resource = new MetaworksObject({
			__className : "org.uengine.essencia.portal.EssenciaProcessAdminContainerResource",
			path: node.original.path
		}, 'body');
				
		resource.delete();		
		refreshTree(node);
	}	
}

function publishItem(node) { 
}

function restoreItem(node) { 
}

function shareItem(node) { 
}

function simulateItem(node) {
	debugger;
	console.log(node);
	if (node.original.nodetype == "process") {
		var resource = new MetaworksObject({
			__className : "org.uengine.modeling.resource.resources.ProcessResource",			
			path: node.original.path
		}, 'body');
			
		resource.simulate();		
	}
}

function versionManager(node) {	
	if (node.original.nodetype == "root" || node.original.nodetype == "folder") {
		var resource = new MetaworksObject({
			__className : "org.uengine.essencia.portal.EssenciaProcessAdminContainerResource",
			path: node.original.path
		}, 'body');
			
		resource.versionManager();		
	}	
}

```

## SubjectExplorer.ejs
```

<div style="height:100%; padding:0 10px">
    <div style="height:25px;background:#fff;overflow:auto;border: 0px solid #aaa">
        <table>
            <tr>
                <th style="width:60px;">Search</th>
                <td>    
                    <input id="ipt_<%=objectId%>" style="width:100%"></input>
                </td>   
            </tr>
        </table>
    </div>
    <div style=" height:96%;background:#fff;overflow:auto;border: 1px solid #aaa">
        <div id="jstreeSub_<%=objectId%>">
            <ul>
                <%=fields.nodeList.here()%>
            </ul>
        </div>
    </div>
</div>

```