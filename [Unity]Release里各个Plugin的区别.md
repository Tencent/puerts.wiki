### V8
这是puerts的默认模式，使用V8作为JS执行的虚拟机。兼容各个主流操作系统。

### Quickjs
使用quickjs作为JS执行的虚拟机。相比V8，quickjs的优势是体积非常小，只有几百K。性能比V8稍差（参见https://bellard.org/quickjs/bench.html
），不支持调试。

### Node.js
使用Node.js作为JS执行的虚拟机，因为Node.js本身也是基于V8，所以基本与V8版本相同（Node.js官方有可能对V8代码进行了一定量魔改）。这个版本和V8不同之处在于可以使用Node.js的大部分API，对npm包的使用也更加便利。

目前Node.js对手机端支持还不好。目前只建议在Editor下使用，用于扩展您的工作流。使用示例在官方demo里可以找到，有一个使用Node.js实现ts编译与代码实时热重载的功能。
