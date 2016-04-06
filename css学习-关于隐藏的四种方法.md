意外发现css中还有clip属性。就像canvas中的clip一样，将rect()剪切掉。
clip 属性剪裁绝对定位元素
在用clip时需要设置 position：absolute。唯一设置剪切属性是 rect(top, right, bottom, left)
通常用在剪切图片上，当rect中的值都是0的时候，就表示没有剪切任何一个像素，从而实现隐藏一个图片或者元素。

关于隐藏 还有其他几个属性也可以做到。下面是一个测试demo，结合浏览器的元素查看已经点击事件来看。
```
<!DOCTYPE html>
<html lang="en">
<head>
     <meta charset="UTF-8">
     <title>关于隐藏的几种方式</title>
     <style type="text/css">
     div{
          background: #ce6;
          width: 100%;
          height: 100px;
          margin-bottom: 20px;
     }
     div.display{
          display: none;
     }
     div.visible{
          visibility: hidden;
     }
     div.opacity{
          opacity: 0;
     }
     div.clip{
          position: absolute;
          clip: rect(0,0,0,0);
     }
     </style>
</head>
<body>
     <div class="display" id="display">
          DOM结构不存在，也不存在事件监听
     </div>
     <div class="visible" id="visible">
          DOM结构不存在，也不存在事件监听
     </div>
     <div class="opacity" id="opacity">
          DOM结构存在，同时存在事件监听
     </div>
     <div class="clip" id="clip">
          DOM结构不存在，也不存在事件监听
     </div>
<script type="text/javascript">
     var $ = function(sel){
          return document.querySelectorAll(sel)
     }

     var divs = $('div');
     for (var i = divs.length - 1; i >= 0; i--) {
          divs[i].onclick = function(e){
               console.log(this);
               alert(this.id);
          }
     };
    
</script>
</body>
</html>
```