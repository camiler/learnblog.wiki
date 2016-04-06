for in 用来遍历对象，键值对。for 用来遍历数组比较方便。  
hasOwnProperty检测对象的自有属性，不会到对象原型中查找，IN会到对象原型链依次查找。
```
var A = {
  x:1,
  y:2,
  z:function(x,y){
    this.x = x;
    this.y = y;
    return this.x + this.y;
  }
};

A.prototype={
  X:"1",
  Y:"2"
};
A.prototype.ab=2;

function b(){
  var obj;
  for(obj in A){
    console.log(A[obj]);
  }
}

b();
var a = A.z(3,4);
console.log(a);
console.log(A.x+";"+A.y);

console.log(A.hasOwnProperty('x'));
console.log('X' in b);

function B(){}
B.prototype = {
  b1:"b1",
  b2:"b2"
};
var bb = new B();
bb.b3="b3";
console.log(bb.b1);
console.log(bb.hasOwnProperty('b1'));
console.log('b1' in bb);
console.log(bb.hasOwnProperty('b3'));
```