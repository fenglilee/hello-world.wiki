
## 2017-06-22
1. Jquery中serializeArray插件的使用：<br>
    * $(selector).serializeArray() 方法可以获得表的所有的数据参数，按照imput控件的name和value组成如下的json格式：
      [ {name: 'firstname', value: 'Hello'}, {name: 'lastname', value: 'World'}, ... ]
2. 对上述方法使用几行javascript代码，可以将其转化为serializeObject，代码如下：<br>
```javacript
jQuery.prototype.serializeObject=function(){
         var obj=new Object();
         $.each(this.serializeArray(),function(index,param){
            if(!(param.name in obj)){
                obj[param.name]=param.value;
            }
        });
        return obj;
    };
```
返回的json对象为：{'firstname':'Hello', 'lastname':'World'}
