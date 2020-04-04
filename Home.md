Welcome to the Project wiki!

This is basically my development environment. It include batch files, make files, multiple libraries and multiple sample programs. They all compile in current versions of Cygwin, Fedora, and Ubuntu. Since there are some programs here written in 2007 that haven't been compiled in years, so "all" might be a slight exaggeration.

## Features
* Utility libraries in C++, C#, Java, and Python.
* Multi-threading library functions, including a novel and efficient multiple-enqueue single-dequeue implementation.
* Sample programs in multiple languages, including HTTP clients and servers in C++, Java, and Python.
* A bash script library. 
* A development environment that is not an IDE, but a code layout structure.

## Current Status
This distribution is READY for public use, but
* This Wiki needs better structure.
* The build instructions only include the C++ library.
* Documentation is incomplete.
* With HOTFIX/0.0.1 this project's priority has been lowered. 

## General notes
Almost all code is object oriented, using Java-like object containers. For example, a C++ thread object is called a Thread. In C++, the Thread object is located in Thread.h and its implementation is in Thread.cpp. The methods `start()` and `run()` operate similarly to the Java library implementation.

Not everything in this distribution is intended to be useful. Some is intended to be joyful and/or amusing. There are a few lilypond source files, some containing original music, some classical. Some sample programs were used for learning: How does this or that work. You might be amused at their naivety or consider using similar technique when needed.

Documentation is lacking. There are .README files which might help, but my current project is to make this Wiki (and therefore the associated code) useful, but this is a work in progress.

## About the author
I am a retired (since 2005) programmer, good enough to make a decent living working for a large company. I've been considered an expert on multi-threading programming, and the techniques used in the libraries and samples are pretty good, even now (at least in that respect.) I program as a hobby and have since I learned how to program.

While I have dabbled in some areas, it's just that, dabbling. For example, The neural net and graphic sample library functions and programs included in the distribution are, at best, way behind the state of the art. I'll try to let you know about other instances where this is true.

I'm a real novice with respect to github. I've used git for years, but haven't explored it. My expertise is kind of at the level a C programmer thrown in to the C++ world and now I need to use lambda functions. The local/remote synchronization functions are new to me.

## [Build Instructions](https://github.com/franke-hub/Project/wiki/The-Build-Environment).
These are incomplete, but the "Step by step Ubuntu Guide" might help. It was written while performing the step-by-step instructions. Also ~/src/log/howto/howto.installLinux.log is the step-by-step guide I use every time I create a virtual machine. This includes more steps and gets you farther, but the Ubuntu Guide gets the C++ libraries completely built.

## Content
* [The C++ libraries](https://github.com/franke-hub/Project/wiki/Included-Libraries).
This needs work but is a start.

## Python
This paragraph is all that I've got time for right now. I install my python library crudely, using a link from site-packages/lib -> /home/userid/src/py/lib installed using sudo. As an aside, ~/src/py/ files work when they're on a read-only file system. Apparently if python can't save the compiled code, it simply and silently won't. 