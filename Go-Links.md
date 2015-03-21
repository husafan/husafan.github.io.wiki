# Writing code in Go

* [Configuring Go](#configuring-go)
* [Setting up a Workspace](#setting-up-a-workspace)
* [Proper Go Formatting and Usage](#proper-go-formatting-and-usage)
* [A Tutorial on Configuring Emacs for Go](#a-tutorial-on-configuring-emacs-for-go)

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