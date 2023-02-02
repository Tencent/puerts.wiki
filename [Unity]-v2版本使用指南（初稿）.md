### 1. 概念
v2版本的优化仅针对Unity Il2cpp模式。目前仅在2020.3.35测试。

简单粗浅地说，新的方式是让il2cpp能尽量直接调用v8，而非原来的C#调用native plugin的方式，减少跨语言的消耗。

因此，使用方式上会有较大的变化（指wrapper生成），API和使用机制上改动不大。

### 2. 安装
由于v2版本尚未稳定，且目前也需要开发者多次重新编译native plugin，因此建议的做法是clone源码下来再安装。

首先，你需要先了解一下[编译指南](https://github.com/Tencent/puerts/wiki/%5BUnity%5D-Plugin%E7%BC%96%E8%AF%91%E6%8C%87%E5%8D%97)的内容，v2版本的编译稍有不同但大致类似（比如不再需要自行下载backend）。

接下来正式开始安装：
1. git clone下puerts项目并切换到unity-2.0.x分支。
2. 在unity项目中，Package Manager里使用`add package from disk`，添加 `puer目录/unity/Assets/core/upm/package.json`
3. 编译mono版本plugin：cd到`puer目录/unity/native_src/`，输入编译命令，比如`node ../cli make --backend v8_9.4 --platform win --platform x64 --debug`
4. 进入Unity的`Player Settings`，添加两个Scripting Define Symbols: `CPP_OUTPUT_TO_NATIVE_SRC_UPM`, `EXPERIMENTAL_IL2CPP_PUERTS`。顺便可将script backend切换为`il2cpp`。
5. 编译il2cpp版本plugin：点击Unity的`PuerTS/Generate FunctionBridge.h`。然后切出去cd到`puer目录/unity/native_src/il2cpp`，输入和步骤3相同的编译命令。
6. 即可正常使用puerts。v2版本puerts的效果将在你编译出il2cpp产物时生效，Editor下还是原版。
 
### 3. 一些详细解释
* 由于我们尽量让v8和il2cpp直接交互，所以il2cpp版本里，wrapper就是C++的形式而非C#的形式。FunctionBridge.h承担的就是原有的wrapper角色。
* FunctionBridge.h目前是需要编译进nativePlugins的，所以il2cpp版本才需要你经常自行编译native plugin.
* 不同函数签名的函数会在FunctionBridge.h里生成一个对应的wrapper函数。当然我们也支持反射的方式调用，其性能目前浅测也相差不大。
* 在Unity中，我们提供了`Generate FunctionBridge.h`，会全量遍历所有Assembly，生成所有函数的wrapper。另外也提供了`Generate FunctionBridge.h(Configure)`，只会为生成列表中配置的类生成wrapper，其余使用反射机制调用。
* `Generate FunctionBridge.h`同时还会生成C#到JS调用的bridge，因此不再需要UsingFunc和UsingAction
* 安装步骤中`CPP_OUTPUT_TO_NATIVE_SRC_UPM`就是为了让FunctionBridge.h直接生成到native_src_il2cpp目录。如果你不是使用upm方式安装puerts，则可以不添加该def，自行将头文件复制过去。

### 4. 兼容性
v2版本有以下地方与原版不一致：
1. DateTime不再映射到js Date对象，见：https://github.com/Tencent/puerts/issues/1145
2. TypedValue只能传给object类型，不具备选择重载的作用。
3. 反射模式下，如果一个函数无重载也无默认参数，不会进行参数检查
4. Ref所使用的下标由['value']变为[0]（尽量使用puer.$ref和puer.$unref的话，不受影响）
5. 1.4版本log中提到过的：2.0版本不自带require

### 5.FAQ
1. ios构建时报hash_map头找不到。

    Unity构建时，一部分头文件不会自动打包到产物xcode项目里。你可以在`你的Unity.app/Contents/il2cpp/external/`下找到缺失的内容，复制到`iosbuild目录/Libraries/external/`即可。
2. 2021及以上版本Puerts_il2cpp.cpp有编译错误

    需要手动添加2021适配宏。在该Puerts_il2cpp.cpp顶部就有，取消该行的注释即可。
    ```
    //#define UNITY_2021_1_OR_NEWER
    ```
3. 2.0不自带require后，我应该如何处理CommonJS格式的模块？

    2.0版本虽然不自带require，但在packages中自带了CommonJS补丁upm包，参见：https://github.com/Tencent/puerts/tree/unity-2.0.x/unity/Assets/commonjs/upm