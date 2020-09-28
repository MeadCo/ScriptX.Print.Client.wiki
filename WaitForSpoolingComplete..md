# Introduction

WaitForSpoolingComplete for ScriptX.Addon works because it is binary code with access to the browser and the OS - it can process the Windows message pump while the javascript thread from which it was called is halted but the browser remains responsive. This is super convenient and allows this commonly seen sequence:

```
factory.printing.Print(false);
WaitForSpoolingComplete();
self.close();
```

or, 

```
for (i=0; i<5; i++) {
   factory.printing.printHtml(docUrl + i + ".aspx");
}
WaitForSpoolingComplete();
```

## The problem 

We need to emulate the behaviour of WaitForSpoolingComplete() but 'modern' javascript with async/await cannot be used ([this article](https://www.meadroid.com/Developers/KnowledgeBank/HowToGuides/ScriptXServices/PrintWithAPI) illustrates a more 'modern' approach) as it would/may require significant code rewrite and/or additional tooling in the development environment. 

The purpose of the ScriptX.Print.Client library is to allow current code to "live on" with, perhaps, a very small number of non-major changes to the code.

The single threaded nature of javascript means it is unacceptable to perform operations that block the thread. Synchronous AJAX calls are deprecated and their use results in a warning message on the console. When they will be removed is unknown, but it is a risky strategy to rely upon them being available. ScriptX.Print.Client library uses AJAX calls to initiate a print and polling AJAX calls to monitor the spooling status of the job. Some prints can take take minutes or more - making these calls synchronous could mean locking the browser for several minutes.

## The solution

The solution is to use the foundation on which modern async/await is built but pared back to its more raw form - i.e. Promises / callbacks.

The idea is that a sequence of code that follows a WaitForSpoolingComplete() can be wrapped into a code block with { } and a little syntactic sugar added to the WaitForSpoolingComplete() call.

So, this trivial example:

```
factory.printing.Print(false);
factory.printing.WaitForSpoolingComplete();
self.close();
```

becomes

```
factory.printing.Print(false);
MeadCo.ScriptX.WaitForSpoolingComplete().finally(function() {
    self.close();
})
```

Note that there is a one line change. The remaining code is substantively unchanged.

There are a number of common scenarios in which the WaitForSpoolingComplete function is used to create synchronous code. Approaches to upodating that code are discussed next.

