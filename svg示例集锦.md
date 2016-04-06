`
<?xml version="1.0" standalone="no"?> <!--  SVG 文件是否是“独立的”，或含有对外部文件的引用。
standalone="no" 意味着 SVG 文档会引用一个外部文件 - 在这里，是 DTD 文件 -->
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN"
"http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd"> <!-- 该 DTD 位于 “http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd”。该 DTD 位于 W3C，含有所有允许的 SVG 元素 -->
`
```
<svg width="100%" height="100%" version="1.0" xmlns="http://www.w3.org/2000/svg">
     <defs>
          <filter id="Gaussian_Blur"><!-- 高斯滤镜 -->
          <feGaussianBlur in="SourceGraphic" stdDeviation="20" /> <!-- stdDeviation 属性可定义模糊的程度   in="SourceGraphic" 这个部分定义了由整个图像创建效果  滤镜效果是通过 <feGaussianBlur> 标签进行定义的。fe 后缀可用于所有的滤镜 -->
          </filter>

          <linearGradient id="orange_red" x1="0%" y1="0%" x2="100%" y2="0%"><!-- 线性渐变 -->
               <stop offset="0%" style="stop-color:rgb(222,14,21);stop-opacity:1"/>
               <stop offset="17%" style="stop-color:rgb(237,122,45);stop-opacity:1"/><!-- 渐变的颜色范围可由两种或多种颜色组成。每种颜色通过一个 <stop> 标签来规定。offset 属性用来定义渐变的开始和结束位置。 -->
               <stop offset="34%" style="stop-color:rgb(231,237,67);stop-opacity:1"/>
               <stop offset="50%" style="stop-color:rgb(21,185,79);stop-opacity:1"/>
               <stop offset="66%" style="stop-color:rgb(49,124,209);stop-opacity:1"/>
               <stop offset="83%" style="stop-color:rgb(95,23,203);stop-opacity:1"/>
               <stop offset="100%" style="stop-color:rgb(205,11,240);stop-opacity:1"/>
          </linearGradient> 
          <radialGradient id="grey_blue" cx="50%" cy="50%" r="50%" fx="50%" fy="50%"><!-- 放射性渐变 -->
               <stop offset="0%" style="stop-color:rgb(200,200,200);stop-opacity:0"/>
               <stop offset="100%" style="stop-color:rgb(0,0,255);stop-opacity:1"/>
          </radialGradient>
     </defs>

     <circle cx="400" cy="50" r="40" stroke="black" stroke-width="2" fill="red" />
     <rect width="300" height="100" style="fill:rgb(0,0,255);stroke-width:1;stroke:rgb(0,0,0);fill-opacity:0.4;stroke-opacity:0.4;filter:url(#Gaussian_Blur)" x="20" y="20" rx="20" ry="20"/>
     <!-- <ellipse cx="500" cy="200" rx="200" ry="80" style="fill:rgb(200,100,50);stroke:rgb(0,0,100);stroke-width:1" /> -->
     <ellipse cx="500" cy="200" rx="190" ry="70" style="fill:url(#orange_red)" />
     <line x1="20" y1="220" x2="200" y2="220" style="stroke:rgb(99,99,99);stroke-width:10" />
     <polygon points="320,300 400,300 360,260" style="fill:url(#grey_blue);stroke:#000;stroke-width:1"/>
     <polyline points="0,400 0,420 20,420 20,440 40,440 40,460" style="fill:white;stroke:red;stroke-width:2"/>
     <path d="M153 334
     C153 334 151 334 151 334
C151 339 153 344 156 344
C164 344 171 339 171 334
C171 322 164 314 156 314
C142 314 131 322 131 334
C131 350 142 364 156 364
C175 364 191 350 191 334
C191 311 175 294 156 294
C131 294 111 311 111 334
C111 361 131 384 156 384
C186 384 211 361 211 334
C211 300 186 274 156 274" style="fill:white;stroke:red;stroke-width:2"/>
     <ellipse cx="500" cy="500" rx="70" ry="40" style="fill:#ff0000;stroke:#000000;stroke-width:2;filter:url(#Gaussian_Blur)"/>

</svg>
```