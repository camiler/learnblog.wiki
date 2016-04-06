```
<html>
   <head>
   <title>circle</title>
   <meta charset="UTF-8">
   <style type="text/css">
   #circle{
       -webkit-transform:rotate(-90deg);
       -webkit-transform-origin:center;
   }

   </style>
   </head>
   <body>

      <svg xmlns="http://www.w3.org/2000/svg" version="1.1" width="100%" height="100%">
      <circle cx="100" cy="100" r="50" fill="transparent" stroke="#00CC66" stroke-width="20"></circle>
      <circle cx="100" cy="100" r="50" fill="transparent" stroke="#FF9933" stroke-width="20" stroke-dasharray="314" stroke-dashoffset="0" id="circle">
      <animate attributeName="stroke-dashoffset" type="translate" from="0" to="-210" dur="2s" fill="freeze"></animate>
      </circle>

      </svg>
   </body>
</html>
```
begin属性定义动画开始时间，从页面加载后开始计算。也可以定义为indefinite表示从不转动。加上js调用beginElement()开始动画。