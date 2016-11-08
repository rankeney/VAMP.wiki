VAMP builds under Qt. The version I use on Windows is Qt 5.4.1 (MSVC 2013, 32 bit). I believe it can be found at:
[Qt 5.4.1.](http://download.qt.io/archive/qt/5.4/5.4.1/qt-opensource-windows-x86-msvc2013_opengl-5.4.1.exe)

At the time of this writing, Qt is at version 5.7.0, though I haven't tried it. I had problems deploying a 5.4.2 version and haven't switched yet.

You will also need LLVM Clang. Read the [Clang Getting Started](http://clang.llvm.org/get_started.html) page for details. VAMP works with Clang version 3.70 (trunk 230884). As of this writing, Clang is at version 3.8.1. I would suggest starting with version 3.70 first. With each Clang release, the interface has been known to change. Unless you are experienced with Clang, it can be tricky to modify the VAMP source code to work.

You will need to modify the VampGUI1.pro file to point to your Clang include and binary and library files. After building Clang, I normally copy these to c:/llvm/3.7/include, c:/llvm/3.7/bin and c:/llvm/3.7/lib.

