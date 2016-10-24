## Error message window

Override the implementation of mw3.showError function as you wish to change.
```
mw3.showError = function(objId, message, methodName){
	if( this.getFaceHelper(objId) && this.getFaceHelper(objId).endLoading)
		this.getFaceHelper(objId).endLoading();
	else
		mw3.endLoading(objId);

	try{mw3.endLoading(objId);}catch(x){}

	html = "<div class='alert alert-warning alert-dismissable'style='width: 100%; text-align: center;'><button type='button' class='close' data-dismiss='alert' aria-hidden='true' onclick='$(this).parent().remove()'>&times;</button><span class='icon-spam'></span> "+ mw3.localize(message)+" <button type='button' class='btn btn-default btn-xs ' data-dismiss='alert' aria-hidden='true' onclick='$(this).parent().remove(); mw3.getObject(" + objId + ")."+ methodName + "()'><span class='glyphicon glyphicon-repeat'></span> Retry</button></div>";

	$('.error_div').append(html);
}

```