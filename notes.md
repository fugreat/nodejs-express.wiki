<markdown>
#充电补血和不明概念解释   
## css基础知识  
###css概念   
概念  
###语法  
[css2在线手册连接](http://www.mb5u.com/tool/css2/)   
[css3在线手册连接](http://www.mb5u.com/tool/css3/)   

四种选择器  
html选择器、id选择器、类选择器、属性选择器  
基本css用法    h1 {color:red;font-size:14px;}  
id选择器与类选择器区别：
ID选择器只能应用一个对象，而类选择器是可以应用到多个样式中。

直接样式表   
```html   
<p style="color:red;font-size=16p"> 样式测试 </p> 
```  
内部样式表
```html  
<header>
   <style type="text/css">
        p{color:red; font-size:16p}
    </style>
</header>
<div class="well jumbotron">
    <p> 样式测试 </p>
</div>
```
外部样式表  
 1. 创建外部.css文件  
```html
 p{color:red; font-size:16p}  
```  
1.1 外部样式表选择的几种情况
```html
        *{font-family: "arial"}         所有对象
        .test{color:red;size:18pt}     class=text
        p{color:red; font-size:16p}    html选择器
        p,span{color:bule; size:18pt}   或
        p span{color:green; size:18pt}  且
        p#id123{color:darkorange; size:18pt}  段落，id=id123
        p.test{color:brown; size:18pt}
        p#hello span{color:red; size:30pt}
```
 2. 链接到外部css  

```html
<link rel="stplesheet" herf= "style.css" type="text/css"/>
```

</markdown>
