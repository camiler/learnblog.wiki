```
<! doctype HTML>
<html>
<head>
     <style type="text/css">
     .box{
          width: 100px;
          height: 100px;
          margin: 300px auto;
          background-color: #fff;
          border: 10px solid #ddd;
         
          outline: 10px solid #ccc;
          /*outline-offset: -2px;*/
          box-shadow: 0 0 0 20px #bbb,
                         0 0 0 30px #aaa,
                         0 0 0 40px #999,
                         0 0 0 50px #888,
                         0 0 0 60px #777,
                         0 0 0 70px #666,
                         0 0 0 80px #555,
                         0 0 0 90px #444,
                         0 0 0 100px #333,
                         0 0 0 110px #222,
                         0 0 0 120px #111,
                         0 0 0 130px #000;

         
     }

     .box:hover{
          transform: rotate3d(0,0,1,180deg);
          transform-origin:center center;
          transition: 3s;
          transition-timing-function:cubic-bezier(.49,.27,.69,.58);
     }
     </style>
</head>
<body>
<div class="box"></div>
</body>
</html>
```
outline-offset可以是负值，这样感觉就显示在border上面了   
box-shadow:  h-shadow v-shadow blur spread color inset;    
分别代表：水平阴影的位置，垂直阴影位置，模糊距离，阴影尺寸，阴影颜色，外部阴影改为内部阴影。