### 使用jquery将表单的里面的值全部转换成{key:value格式}

#### 定义

```
(function($){
	    $.fn.serializeJson=function(){
	        var serializeObj={};
	        var array=this.serializeArray();
	        var str=this.serialize();
	        $(array).each(function(){
	            if(serializeObj[this.name]){
	                if($.isArray(serializeObj[this.name])){
	                    serializeObj[this.name].push(this.value);
	                }else{
	                    serializeObj[this.name]=[serializeObj[this.name],this.value];
	                }
	            }else{
	                serializeObj[this.name]=this.value; 
	            }
	        });
	        return serializeObj;
	    };
	})(jQuery);
```

#### 使用

```
var jsonObj = jQ('#form1').serializeJson();
```