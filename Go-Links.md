# Writing code in Go

* [Configuring Go](#configuring-go)
* [Setting up a Workspace](#setting-up-a-workspace)
* [Proper Go Formatting and Usage](#proper-go-formatting-and-usage)
* [A Tutorial on Configuring Emacs for Go](#a-tutorial-on-configuring-emacs-for-go)
* [Debugging Go Using GDB (ext)] (http://golang.org/doc/gdb)

***

# Effective Go

* [Effective Go (ext)](https://golang.org/doc/effective_go.html#composite_literals)
* [Go Testing Library Testify](#go-testing-library-testify)
* [Go Best Practices](#go-best-practices)
* [Slice Tricks (Vector-esque slices)(ext)](https://code.google.com/p/go-wiki/wiki/SliceTricks)
* [A Good Blog Primer on Interfaces (ext)](http://jordanorelli.com/post/32665860244/how-to-use-interfaces-in-go)
* [No Need for Generics](#why-go-does-not-need-generics)

***

# Basics

* [Strings, bytes, runes and characters in Go (ext)](https://blog.golang.org/strings)

### Configuring Go
The following link contains instructions on configuring Go on your system. Personally, I have OS X 10.10, so I can't speak to your experience on other machines, but the steps worked wonderfully for me. One gotcha: make sure any previous installation of Go is uninstalled. For instance, if you ever installed Go from a binary, be sure to delete it from /usr/local/go or wherever it installed to.

[Installing Go from source](https://golang.org/doc/install/source)

### Setting up a Workspace
Once your environment has been installed, you should go through the following tutorial to set up a Go workspace on your machine.

[How to Write Go Code](https://golang.org/doc/code.html)

### Proper Go Formatting and Usage
The Effective Go page contains documentation on how to write Go code, such as proper naming conventions, the best way to use control flows, etc.

[Effective Go](https://golang.org/doc/effective_go.html)

### A Tutorial on Configuring Emacs for Go

By following these steps, Emacs can be configured to have Go syntax highlighting, code jumping, auto-formatting and code-completion.

[Configure Emacs as a Go Editor From Scratch](http://tleyden.github.io/blog/2014/05/22/configure-emacs-as-a-go-editor-from-scratch/)

### Go Testing Library Testify

A testing library in Go that contains many of the utilities seen in frameworks for other languages, such as mocks, assert*, etc.

[Testify](https://github.com/stretchr/testify#mock-package)

### Go Best Practices

This section serves as a compilation of links to different "best-practices" articles and resources on programming in Go.
  * [Resources for new Go programmers](http://dave.cheney.net/resources-for-new-go-programmers)
  * [Go Best Practices at SoundCloud](http://peter.bourgon.org/go-in-production/)
  * [Go Best Practices at Gobot](http://matt.aimonetti.net/posts/2014/04/28/refactoring-go-code/)

### Why Go Does Not Need Generics

It may appear that Go has issues when it comes to collections since collection types are not automatically up-cast. For instance, the following is a compile error:

`
    var collection map[interface{}]uint8 = make(map[uint8]uint8)
`

This means that you cannot define a struct with a "generic" map type, and initialize it to a specific type inside a constructor. However, there is an elegant solution in the use of interfaces as [described in this article](http://blog.jonathanoliver.com/golang-has-generics/).