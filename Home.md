欢迎来到 `Adobe-ExtendScript` 的 wiki!

这个 wiki 主要是帮助理解核心原理以及逻辑，请自行跳转到需要的位置

> 这只是我太无聊了其实很简单，调用`child_process.exec`载入预先设定好的脚本字符串然后得到结果。

### 核心

核心其实很简单，这只是为了帮助新手加速了解.

在Node中可以调用`child_process`模块的`exec`和`execSync`方法，就像在 `cmd` 和 `终端` 一样.

>ps: 这就是核心，没错就是这么简单。

既然我们知道了 `Node.child_process.exec`, 那么要实现逻辑方法就比较简单了。

使用 exec 调用软件(如果没启动将会启启动)执行引入脚本，没错也是这么简单。

### 逻辑

引入`adobe-extendscript`脚本后，直接调用方法，这将会执行一定的预设处理

#### 预处理

模块将会获取到配置项进行处理，比如获取应用名称去查找软件的路径。

处理完成后将会去获取引入的脚本，然后将其读取内容保存到临时文件保存起来，防止文件突然消失或其他导致异常。

处理完引入的脚本，去处理调用模块时的内容的脚本(ps: `extendscript(脚本字符串)`)，将其使用try保护起来，让其可以获取到错误值。

#### 运行

预处理好的字符串和脚本，将会已`Adobe CEP`处理机制可以运行的方式在生产一个运行脚本，让软件进行启动运行。

#### 获取结果
> 如何得到结果？
>  
这是一个问题也很简单，只需要在运行脚本里面在包装上一层，将内容和错误通过`CEP`生成一个`结果文件`，让模块去获取即可。

### 平台差异化(关键)

在`Windows`和`Mac`中他们其中的运行方式肯定存在差异化。

在`Windows`中`exec`方法存在`进程同步锁`这将导致必须关闭软件进程`exec`才能得到回调。
> 解决方法：不在使用`exec`方法提供的回调，包装一个`Promise`然后去监听目录，在得到`结果文件`后结束`Promise`。  
> 风险：因为`exec`进程没有结束，但是方法已经结束了，这样你的电脑就得到了一个 `无根的进程`，但是他会挂载在你的Node下直到软件`exec`启动或运行的软件结束进程。

# English

Translated with www.DeepL.com/Translator (free version)

Welcome to the `Adobe-ExtendScript` wiki!

This wiki is mainly to help understand the core principle and logic, please jump to the location you need

> This is just me being bored, it's actually very simple, call `child_process.exec` to load a pre-defined script string and get the result.

### Core

The core is actually quite simple, this is just to help newbies get up to speed.

You can call the `exec` and `execSync` methods of the `child_process` module in Node, just like in `cmd` and `terminal`.

>ps: This is the core, yes it's that simple.

Now that we know `Node.child_process.exec`, it's relatively simple to implement the logical methods.

Use exec to call the software (which will start if it doesn't) to execute the introduction script, and yes, it's that simple.

### Logic

After introducing the `adobe-extendscript` script, the method is called directly, which will perform some pre-processing

#### preprocessing

The module will get the configuration items and process them, like getting the application name to find the path to the software.

After processing, it will fetch the introduced script and save its readings to a temporary file to prevent the file from suddenly disappearing or otherwise causing exceptions.

After processing the introduced script, it will go to the script (ps: `extendscript(script string)`) that handles the content when calling the module, and protect it with try so that it can get the error value.

#### runs

The pre-processed strings and scripts will be run by the `Adobe CEP` processing mechanism to produce a run script that will allow the software to start and run.

#### Get Results
> How do I get the results?
>
This is a very simple problem, just wrap a layer inside the runtime script to generate a `result file` with the content and errors through `CEP` and let the module get it.

### Platform differentiation (key)

There are definitely differences in the way they run in `Windows` and `Mac`.

In `Windows` the `exec` method has a `process synchronization lock` which will cause the software process `exec` to have to be closed to get the callback.
> Solution: Instead of using the callbacks provided by the `exec` method, wrap a `Promise` and listen to the directory, and end the `Promise` after getting the `result file`.  
> Risk: Since the `exec` process is not finished, but the method is finished, your computer gets a `rootless process`, but it will be mounted under your Node until the software `exec` starts or the running software finishes the process.