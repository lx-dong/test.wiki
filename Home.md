`<div>HelloWord!</div>`
`<script src="http://cdn.bootcss.com/jquery/2.1.1/jquery.js"></script>`
`<script>`

`(function($){`
`$.fn.extend({`
`myPlugin:function(opt,callback){`
`var $this = $(this);`
`var setting = {`
`size:'10',`
`color:'red',`
`font:'20'`
`}`
`$.extend( true,setting,opt);//深度复制，数组不会受opt改变影响`
`callback(setting.size);`
`callback(setting.color);`
`callback(setting.font);`
`callback.call($this,setting.toArrayList());`
`}`
`});`
`})(jQuery)`

`var opt = Object();`
`opt.size = "123";`

`$("div").myPlugin(opt,a);`
`function a(a){`
`$(this).html("nice");`
`var info = "";`
`for(var i = 0; i < arguments.length ; i ++){`
`info += arguments[i];`
`}`
`alert(info);`
`}`
`</script>`