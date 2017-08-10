# scroll失效

问题：当html与body同时设置height:100%，width:100%，overflow:auto时body上scroll事件无法触发，scrollTop为0

解决方法：body下第一个div设置宽高都占满整个窗口，可以使用以下方法：
{position:absolute;
top:0;
left:0;
right:0;
bottom:0;
}
再加上overflow:auto,以这个div为容器，可以监听这个容器的scroll事件，完成滚动加载等操作