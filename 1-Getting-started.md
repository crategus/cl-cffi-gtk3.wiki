## Installation

The first thing to do is to download the `cl-cffi-gtk3` source and to install it. The latest
version is available from the repository at [github.com/crategus/cl-cffi-gtk3](https://github.com/crategus/cl-cffi-gtk3). 
The `cl-cffi-gtk3` library is ASDF installable and can be loaded with the command `(asdf:load-system :cl-cffi-gtk3)` 
from the Lisp prompt. The library is developed with the Lisp SBCL 2.1 on a Linux system and GTK 3.24.
The library compiles and the demos run with Windows 10.

The minimum version requirements are GTK 3.24 and GLIB 2.56.

The `cl-cffi-gtk3` library depends on the `cl-cffi-glib`, `cl-cffi-gdk-pixbuf`, `cl-cffi-pango`, and `cl-cffi-cairo` libraries. 
The libraries are available for download at [Github Crategus](https://github.com/crategus). These libraries provide the Lisp 
bindings to the GLib, GObject, GIO, GdkPixbuf, Pango, and Cairo libraries. The libraries can be loaded separately with the 
following commands:

```
   (asdf:load-system :cl-cffi-glib)
   (asdf:load-system :cl-cffi-gdk-pixbuf)
   (asdf:load-system :cl-cffi-pango)
   (asdf:load-system :cl-cffi-cairo)
```

Please consult the ASDF documentation which is available at
[common-lisp.net/project/asdf/](http://common-lisp.net/project/asdf/)
for configuring ASDF to find your systems.

The `cl-cffi-gtk3` library depends further on the following libraries:

* CFFI

  The Common Foreign Function Interface, purports to be a portable foreign function interface for
  Common Lisp. See [common-lisp.net/project/cffi/](http://common-lisp.net/project/cffi/).

  **Warning:** Yout must use the version 0.22.0 or newer of the CFFI library.
  Older versions of CFFI are no longer compatible with the implementation of the `cl-cffi-gtk3` library.

* Trivial-Garbage

  Provides a portable API to finalizers, weak hash-tables and weak pointers on all major CL
  implementations. See [common-lisp.net/project/trivial-garbage/](http://common-lisp.net/project/trivial-garbage/).

* Iterate

  Is a lispy and extensible replacement for the LOOP macro.
  See [common-lisp.net/project/iterate/](http://common-lisp.net/project/iterate/).

* Bordeaux-Threads

  Lets you write multi-threaded applications in a portable way.
  See [common-lisp.net/project/bordeaux-threads/](http://common-lisp.net/project/bordeaux-threads/).

* Closer-MOP

  Closer to MOP is a compatibility layer that rectifies many of the absent or incorrect MOP features as
  detected by MOP Feature Tests. See [common-lisp.net/project/closer/closer-mop.html](http://common-lisp.net/project/closer/closer-mop.html)

Information about the installation can be obtained with the [gtk:cl-cffi-gtk-build-info](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_cl-cffi-gtk-build-info.html) function. This is an example for the output, when calling the function from the Lisp 
prompt after loading the library:

```
* (gtk:cl-cffi-gtk-build-info)

cl-cffi-gtk3 version: 0.1.0
cl-cffi-gtk3 build date: 13:4 4/5/2023
GTK version: 3.24.33
GLIB version: 2.72.4
GDK-Pixbuf version: 2.42.8
Pango version: 1.50.6
Cairo version: 1.16.0
Machine type: X86-64
Machine version: Intel(R) Core(TM) i5-5200U CPU @ 2.20GHz
Software type: Linux
Software version: 5.19.0-38-generic
Lisp implementation type: SBCL
Lisp implementation version: 2.1.11.debian
```

## Simple Window

The `cl-cffi-gtk3` source distribution contains the complete source to all of the examples used
in this tutorial. To begin the introduction to GTK, the output of the simplest program possible is shown:

![Simple Window](https://github.com/crategus/cl-cffi-gtk3/blob/master/doc/image/window-simple.png "Simple Window")

The program creates a 200 x 200 pixel window. In this case the window has the default title "sbcl". The
window can be sized and moved. First in [Simple Window in C](#simple-window-in-c) the C program of the
GTK 3 Reference Manual (Version 3.14) is presented to show the close connection between the C library and the
implementation of the Lisp binding. The code of the Lisp program is shown in [Simple Window in Lisp](#simple-window-in-lisp).

#### Simple window in C

```
#include <gtk/gtk.h>

int main (int argc, char *argv[])
{
  GtkWidget *window;

  gtk_init (&argc, &argv);

  window = gtk_window_new (GTK_WINDOW_TOPLEVEL);

  g_signal_connect (window, "destroy", G_CALLBACK (gtk_main_quit), NULL);

  gtk_widget_show (window);

  gtk_main ();

  return 0;
}
```

#### Simple Window in Lisp

```
;;;; Example Simple Window - 2023-4-5
;;;;
;;;; This example shows a very simple window. The program creates a 200 x 200
;;;; pixel window. In this case the window has the default title "sbcl". The
;;;; window can be sized and moved.

(in-package :gtk3-example)

(defun example-window-simple ()
  (gtk:within-main-loop
    (let (;; Create a toplevel window.
          (window (gtk:window-new :toplevel)))
      ;; Signal handler for the window to handle the signal "destroy".
      (g:signal-connect window "destroy"
                        (lambda (widget)
                          (declare (ignore widget))
                          (gtk:leave-gtk-main)))
      ;; Show the window.
      (gtk:widget-show-all window))))
```

The examples of this tutorial are defined in the `gtk3-example` package. You can load this package on the Lisp prompt and execute the examples of this tutorial. You can start the first example the following way:

```
* (asdf:load-system :gtk3-example)
T
* (gtk3-example:example-window-simple)
#<SB-THREAD:THREAD "cl-cffi-gtk main thread" RUNNING {100726C003}>
1
```

The [`gtk:within-main-loop`](http://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_within-main-loop.html) 
macro is a wrapper around a GTK program. The functionality of the macro corresponds
to the C functions `gtk_init()` and `gtk_main()` which initialize and start a GTK
program. Both functions have corresponding Lisp functions. The function `gtk_main()` is
exported as the Lisp [`gtk:main`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_main.html) function.
The corresponding Lisp function to `gtk_init()` is called internally when loading the library, but is not exported.

Already in this simple example, a signal is connected to the created window. More about signals and
callback functions follows in [Introduction to Signal and Callbacks](#introduction-to-signals-and-callbacks). 
The "destroy" signal is emitted when the user quits the window. The [`g:signal-connect`](https://crategus.com/books/cl-cffi-gtk3/pages/gobject_fun_signal-connect.html) function connects a Lisp lambda function to this signal, which calls the 
[`gtk:leave-gtk-main`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_leave-gtk-main.html) function
to destroy the GTK main loop. Like the [`gtk:within-main-loop`](http://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_within-main-loop.html) macro the [`gtk:leave-gtk-main`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_leave-gtk-main.html) function is special for the Lisp 
binding. It calls internally the C function `gtk_main_quit()`, but does some extra work to finish the Lisp program.

Only two further functions are needed in this simple example. The window is created with the
[`gtk:window-new`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-new.html) function. The keyword `:toplevel` 
tells GTK to create a toplevel window. The second [`gtk:widget-show-all`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-show-all.html) function displays the new window.

In addition to the [`gtk:widget-show-all`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-show-all.html) function
the [`gtk:widget-show`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-show.html) function is available. It only
displays the widget, which is the argument to the function. The [`gtk:widget-show-all`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-show-all.html) function displays the window and all the child widgets it contains. For the first simple window, 
this makes no difference, because the window has no child widgets.

## More about the Lisp binding to GTK