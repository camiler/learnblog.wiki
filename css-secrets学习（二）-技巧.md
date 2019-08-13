## 1、关于媒体查询   
>媒体查询的断点不应该由具体的设备来决定，而应该根据设计自身来决定。 不仅是因为我们的网站需要面向的设备太多了（尤其是当我们考虑到未来的设备时），还因为一个网站在桌面端可能会以任意尺寸的窗口来显示。如果你有信心做到让你的设计在任何可能出现的视口尺寸下都能工作良好，谁关心这些设备的分辨率具体是多少呢？   
>* 使用百分比长度来取代固定长度。如果实在做不到这一点，也应该尝试使用与视口相关的单位（vw、vh、vmin 和 vmax），它们的值解析为视口宽度或高度的百分比。   
>* 当你需要在较大分辨率下得到固定宽度时，使用 max-width 而不是 width，因为它可以适应较小的分辨率，而无需使用媒体查询。   
>* 不要忘记为替换元素（比如 img、object、video、iframe 等）设置一个 max-width，值为 100%    
>* 万一背景图片需要完整地铺满一个容器，background-size: cover 这个属性可以做到这一点，不管容器的尺寸如何变化。但是，我们也要绷紧一根弦儿——带宽并不是无限的，因此，在移动网页中通过 CSS 来把一张大图缩小显示往往是不太明智的。    
>* 当图片（或其他元素）以行列式进行布局时，让视口的宽度来决定列的数量。弹性盒布局（即 Flexbox），或者 display: inline-block 加上常规的文本折行行为，都可以实现这一点。   
>* 在使用多列文本时，指定 column-width（列宽）而不是指定 column-count（列数），这样它就可以在较小的屏幕上自动显示为单列布局。      
>“结果我们发现，想让网页在一堆不同的设备上合理展示，只需要在最终产品上添加一丁点儿 CSS 媒体查询就可以了。这件事情之所以这么简单，关键在于我们的布局原本就是弹性可伸缩的。因此，优化网页在小屏幕上的表现，其实只意味着把一些外边距收拢到最小程度，然后再把因为屏幕太窄而无法显示成双列的侧栏调整为单列布局而已。”   
>如果你发现你自己需要一大堆的媒体查询才能让你的设计适应大大小小不同的屏幕，那不妨往后退一步，重新审视你的代码结构。因为在所有的情况下，响应式都不是唯一需要考虑的因素。   
   
## 2、DRY： Don't repeat yourself  
尽量避免重复 比如下面button的例子   
```
<!DOCTYPE html>
<html lang="en">
<head>
     <meta charset="UTF-8">
     <title>102-css编码技巧</title>
     <style type="text/css">
     .btn-wrap{
          text-align: center;
          font-size: 16px;
     }
     .button{
          padding: .3em 1.2em;
          border: 1px solid rgba(0,0,0,.1);
          background: #58a linear-gradient(hsla(0,0%,100%,.2),
                                           transparent);
          border-radius: .2em;
          box-shadow: 0 .05em .25em rgba(0,0,0,.5);
          color: white;
          text-shadow: 0 -.05em .05em rgba(0,0,0,.5);
          font-size: 125%;
          line-height: 1.5;
          /* 推荐使用 HSLA 而不是 RGBA 来产生半透明的白色，因为它的字符长度更短，打起来也更快。这归功于它的重复度更低。 */
     }
     .button.ok{
          background-color: #6b0;
     }
     .button.cancel{
          background-color: #c00;
     }
     </style>
</head>
<body>
     <div class="btn-wrap">
          <button class="button ok">确定</button>
          <button class="button cancel">取消</button>
     </div>
</body>
</html>
```
line-height  and  font-size depends on parent element. and set color in single style eg: ok  cancel.    
shadow通过 把半透明的黑色或白色叠加在主色调上，即可产生出主色调的亮色和暗色变体 来实现。   
  
## 3、关于预处理器   
未来css说不定会做到像预处理器那样有变量，有循环。所以所有开始一个项目时都先用原生css，当不能保持DRY原则时再用sass之类的预处理器。   