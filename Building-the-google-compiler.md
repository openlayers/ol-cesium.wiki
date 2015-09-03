When building the standalone version of ol3-cesium, ol3cesium.js, the compiler complains
on goog.require's that don't have corresponding goog.provide's. This happens on
goog.require's for "ol" namespaces, because, when building ol3cesium.js, we don't pass
"ol" source files to the compiler.

To prevent this compilation error we set the brokenClosureRequiresLevel compiler option to
"off". This option is not available on the command line, so setting it to "off" requires
building our own  version of the compiler.

Building the compiler:
```
$ git clone git@github.com:google/closure-compiler.git
$ # edit the CompilerOptions.java file and set `brokenClosureRequiresLevel` to
$ # `CheckLevel.OFF` in the `CompilerOptions` constructor.
$ ant jar
$ mkdir compiler-20140611 # use the correct date here!
$ cp build/compiler.jar compiler-20140611/
$ zip -r compiler-20140611.zip compiler-20140611 
adding: compiler-20140611/ (stored 0%)
adding: compiler-20140611/compiler.jar (deflated 9%)
```