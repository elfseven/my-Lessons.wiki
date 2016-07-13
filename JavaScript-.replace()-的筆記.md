/*1、 字符串的字节长度  2、 取出指定位置的字符，如：0,3,5,9等  3、 查找指定字符是否在以上字符串中存在，如：i，c ，b等 4、 替换指定的字符，如：g替换为22,ss替换为b,将（test）替换为TEST等操作方法  5、 截取指定开始位置到结束位置的字符串，如：取得1-5的字符串 6、 找出以上字符串中出现次数最多的字符和出现的次数  7、 遍历字符串，并将遍历出的字符两头添加符号“@”输出至当前的文档页面*/



var myString = "abaasdffggghhjjkkgfddsssss3444343(test)";
var stringLength = 0;
var a=myString[0];
var b=myString[3];
var c=myString[5];
var d=myString[9];
var e=myString.match("i")
var f=myString.match("c");
var g=myString.match("b");

console.log(stringLength = myString.length);
console.log(a,  b, c, d, e, f, g);
console.log(myString.replace(/g/ig,"22"));
console.log(myString.replace(/ss/ig,"b"));//replace()只能替换一次，如需要替换多个，需要正则表达式 regular expression RegExp
console.log(myString.replace(/\(test\)/ig,"TEST"));//**需要对 () 做 escape 
