## Contents
* [Background knowledge](#background-knowledge)
* [Getting started to use it](#getting-started-to-use-it)
* [Getting started to expand it](#getting-started-to-expand-it)

## Background knowledge

Using this project as financial calculator doesn't require much programming skills. Basic `C#` skills plus a little bit of advanced stuff [(see later in this page)](#background-knowledge-for-user). If you are familiar with `C#`, `Java`, `C++` or any similar programming language, you can pick this project up pretty easily. If you are familiar with `VBA`, you are welcomed to use this project within your `Visual Basic .Net` project. For those who have less exposure to programming, learning `C#` 101 is not difficult and can be quite useful.

### Language support

Besides `C#`, [`Visual Basic .NET`](https://msdn.microsoft.com/en-us/library/2x7h1hfk.aspx), [`F#`](https://msdn.microsoft.com/en-us/visualfsharpdocs/conceptual/visual-fsharp), [`IronPython`](http://ironpython.net/), [`C++/CLI`](https://msdn.microsoft.com/en-us/library/68td296t.aspx) are also naturally supported and you are free to use them. Be aware of their special syntax and tricks. But only codes written in `C#` can be merged as contributions so far.

### Background knowledge for user:
_Note that there are countless great materials to be found on the Internet for getting started with `.Net` and `C#` programming, I will simply list those knowledge sets as bullet points and provide no further descriptions._
* [Fundamental C# programming](https://msdn.microsoft.com/en-us/library/a72418yk.aspx) (syntax, operator, arrays, oop, if, loops and so on). 
* [Lambda Expression](https://msdn.microsoft.com/en-us/library/bb397687.aspx)
* [LINQ](https://msdn.microsoft.com/en-us/library/bb397933.aspx)

### Background knowledge for developers:
* everything above
* [Reflection](https://msdn.microsoft.com/en-us/library/mt656691.aspx)
* [Custom Attribute](https://msdn.microsoft.com/en-us/library/mt653985.aspx)
* [XML Documentation Comments](https://msdn.microsoft.com/en-us/library/b2s063f7.aspx)
* [Parallel Programming](https://msdn.microsoft.com/en-us/library/dd460693.aspx)

## Getting started to use it
First, download and build the project, you will see `MathFuncConsole.exe` in `\MathFuncConsole\MathFuncConsole\bin\Debug\` folder.
Second, initial solution in your [favorite language](#language-support)), add reference to `MathFuncConsole.exe`
Third, you can use data types and functions after adding following namespaces into your code file:
`MathFuncConsole.MathObjects.Applications` contains abstraction for assets and models.
`MathFuncConsole.MathObjects.Helper` contains calculation methods.

Another way to use it is using C# interactive environment inside Visual Studio. It is a quick way to use and it is more suitable for light usage. You can type C# as scripts and get immediate line-by-line results. Check [this blog](https://johnkoerner.com/csharp/the-c-interactive-window-in-visual-studio-2015-update-1/) for more information.

## Getting started to expand it
Since this is a building-wheel project, I build the infrastructure and then enjoyed writing my implementations of models and algorithms and I hope you can have similar pleasure as I do. I am very open to communication for any enhancement and love to merge more exciting improvement into the master branch. However, I do have some restrictions for merging request due to my programming level.

There are a lot of on-going project in the [`Projects` tab](https://github.com/gokurakujoudo/MathFuncConsole/projects) and you can work on any of it at any time. Also, writing unit tests and Wiki are welcomed.

This project may be under huge refactoring occasionally, some higher level of abstraction may take place so that don't panic if you see a big difference in code structure. 