通过label以及伪类实现：
```
<!-- 自定义复选框的样式 -->
<!DOCTYPE html>
<html lang="en">
<head>
     <meta charset="UTF-8">
     <title>复选框</title>
     <style type="text/css">
          body > div{
               margin: 30px auto;
               font-size: 16px;
          }
          input[type="checkbox"] + label::before {
                    /* non-break space */
              content: '\a0'; /* 不换行空格 */
              display: inline-block;
              /* vertical-align: .2em; */
              width: .8em;
              height: .8em;
              margin-right: .2em;
              border-radius: .2em;
              background: silver;
              text-indent: .15em;
              line-height: .65;
          }
          input[type="checkbox"]:checked + label::before{
               content: '\2713';
               background: yellowgreen;
          }
          input[type="checkbox"]:focus + label::before {
              box-shadow: 0 0 .1em .1em #58a;
          }

          input[type="checkbox"]:disabled + label::before {
              background: gray;
              box-shadow: none;
              color: #555;
          }

          input[type="checkbox"] {
              position: absolute;
              clip: rect(0,0,0,0);
              /* 我们需要把原来的复选框以一种不损失可访问性的方式给隐藏起来，这意味着我们不能使用 display: none，因为那样会把它从键盘 tab 键切换焦点的队列中完全删除掉 */
          }

          /* 在使用宽松的选择符时一定要小心。对于那些没有 label 跟在后面的复选框来说（比如它是被嵌套进一个 label 的），使用 input[type="checkbox"] 选择符也会把它们隐藏掉，从而损害可用性。 */
     </style>
</head>
<body>
     <div>
          <input type="checkbox" id="awesome">
          <label for="awesome">Awesome!</label>
          <input type="checkbox" id="awesome" disabled="disabled">
          <label for="awesome">Awesome!</label>
     </div>
</body>
</html>
```