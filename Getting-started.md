## Installation

The first thing to do is to download the `cl-cffi-gtk3` source and to install it. The latest
version is available from the repository at [github.com/crategus/cl-cffi-gtk3](https://github.com/crategus/cl-cffi-gtk3). 
The `cl-cffi-gtk3` library is ASDF installable and can be loaded with the command `(asdf:load-system :cl-cffi-gtk3)` 
from the Lisp prompt. The library is developed with the Lisp SBCL 2.0 on a Linux system and GTK 3.24. Furthermore, 
the library runs successfully with Clozure Common Lisp and CLISP on Linux. The library compiles and the demos run with
Windows 10.

The minimum version requirements are GTK 3.24 and GLIB 2.48.

GTK depends on the libraries GLib, GObject, GDK, GDK-Pixbuf, GIO, Pango, and Cairo. These libraries
can be loaded separately with the following commands:
```
   (asdf:load-system 'cl-cffi-glib)
   (asdf:load-system 'cl-cffi-gdk-pixbuf)
   (asdf:load-system 'cl-cffi-pango)
   (asdf:load-system 'cl-cffi-cairo)
```
Please consult the ASDF documentation which is available at
[common-lisp.net/project/asdf/](http://common-lisp.net/project/asdf/)
for configuring ASDF to find your systems.

The `cl-cffi-gtk` library depends further on the following libraries:

* CFFI

  the Common Foreign Function Interface, purports to be a portable foreign function interface for
  Common Lisp.
  See [common-lisp.net/project/cffi/](http://common-lisp.net/project/cffi/).

  **Warning:** Yout must use the version 0.22.0 or newer of the CFFI library.
  Older versions of CFFI are no longer compatible with the implementation of the `cl-cffi-gtk3` library.

* Trivial-Garbage

  provides a portable API to finalizers, weak hash-tables and weak pointers on all major CL
  implementations. See [common-lisp.net/project/trivial-garbage/](http://common-lisp.net/project/trivial-garbage/).

* Iterate

  is a lispy and extensible replacement for the LOOP macro.
  See [common-lisp.net/project/iterate/](http://common-lisp.net/project/iterate/).

* Bordeaux-Threads

  lets you write multi-threaded applications in a portable way.
  See [common-lisp.net/project/bordeaux-threads/](http://common-lisp.net/project/bordeaux-threads/).

* Closer-MOP

  Closer to MOP is a compatibility layer that rectifies many of the absent or incorrect MOP features as
  detected by MOP Feature Tests. See [common-lisp.net/project/closer/closer-mop.html](http://common-lisp.net/project/closer/closer-mop.html)

Information about the installation can be obtained with the [gtk:cl-cffi-gtk-build-info](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_cl-cffi-gtk-build-info.html) function. This is an
example for the output, when calling the function from the Lisp prompt after loading the library:

```
* (cl-cffi-gtk-build-info)

cl-cffi-gtk version: 1.0.0
cl-cffi-gtk build date: 21:37 5/12/2021
GTK version: 3.24.23
GLIB version: 2.66.1
GDK-Pixbuf version: 2.40.0
Pango version: 1.46.2
Cairo version: 1.16.0
Machine type: X86-64
Machine version: Intel(R) Core(TM) i5-4210U CPU @ 1.70GHz
Software type: Linux
Software version: 5.8.0-50-generic
Lisp implementation type: SBCL
Lisp implementation version: 2.0.6.debian
```


## Simple Window

The `cl-cffi-gtk3` source distribution contains the complete source to all of the examples used
in this tutorial. To begin the introduction to GTK, the output of the simplest program possible is shown:

![Simple Window](https://github.com/crategus/cl-cffi-gtk3/blob/master/doc/image/window-simple.png "Simple Window")

The program creates a 200 x 200 pixel window. In this case the window has the default title "sbcl". The
window can be sized and moved. First in [Simple Window in C](#simple-window-in-c) the C program of the
<ulink url="http://developer.gnome.org/gtk3/3.14/gtk-getting-started.html#id-1.2.3.3"> GTK 3 Reference
Manual (Version 3.14)</ulink> is presented to show the close connection between the C library and the
implementation of the Lisp binding. The code of the Lisp program is shown in
<xref linkend="example-window-simple"/>.

#### Simple window in C

```
#include &lt;gtk/gtk.h>

int main (int argc, char *argv[])
{
  GtkWidget *window;

  gtk_init (&amp;argc, &amp;argv);

  window = gtk_window_new (GTK_WINDOW_TOPLEVEL);

  g_signal_connect (window, "destroy", G_CALLBACK (gtk_main_quit), NULL);

  gtk_widget_show (window);

  gtk_main ();

  return 0;
}
```

#### Simple Window in Lisp

```
;;;; Example Simple Window - 2022-12-22
;;;;
;;;; This example shows a very simple window. The program creates a 200 x 200
;;;; pixel window. In this case the window has the default title "sbcl". The
;;;; window can be sized and moved.

(in-package :gtk3-example)

(defun example-window-simple-demo (&optional application)
  (within-main-loop
    (let (;; Create a toplevel window.
          (window (gtk:window-new :toplevel)))
      ;; Add the window to the list of windows of the application
      (when application
        (setf (gtk:window-application window) application))
      ;; Signal handler for the window to handle the signal "destroy".
      (g:signal-connect window "destroy"
                        (lambda (widget)
                          (declare (ignore widget))
                          (leave-gtk-main)))
      ;; Show the window.
      (gtk:widget-show-all window))))
```

The examples of this tutorial are defined in the `gtk3-example` package. You can load this package on the Lisp prompt and execute the examples of this tutorial. You can start the first example the following way:

```
* (asdf:load-system :gtk3-example)
T
* (gtk3-example:example-window-simple)
#&lt;SB-THREAD:THREAD "cl-cffi-gtk main thread" RUNNING {10040EEB83}&gt;
1
*
```

The macro [`gtk:within-main-loop`](http://crategus.com/books/cl-cffi-gtk/pages/gtk_fun_within-main-loop.html) 
is a wrapper around a GTK program. The functionality of the macro corresponds
to the C functions `gtk_init()` and `gtk_main()` which initialize and start a GTK
program. Both functions have corresponding Lisp functions. The function `gtk_main()` is
exported as the Lisp [`gtk:main`](http://crategus.com/books/cl-cffi-gtk/pages/gtk_fun_gtk-main.html) function. 
The corresponding Lisp function to `gtk_init()` is called internally when loading the library, but is not exported.

Already in this simple example, a signal is connected to the created window. More about signals and
callback functions follows in <xref linkend="Introduction_to_Signals_and_Callbacks"/>. The "destroy"
signal is emitted when the user quits the window. The function &g-signal-connect; connects a Lisp
lambda function to this signal, which calls the function &leave-gtk-main; to destroy the GTK main loop.
Like the macro &within-main-loop; the function &leave-gtk-main; is special for the Lisp binding. It calls
internally the C function <code>gtk_main_quit()</code>, but does some extra work to finish the Lisp
program.

    Only two further functions are needed in this simple example. The window is created with the function
    &gtk-window-new;. The keyword <code>:toplevel</code> tells GTK to create a toplevel window. The second
    function &gtk-widget-show-all; displays the new window.
   </para>
   <para>
    In addition to the function &gtk-widget-show-all; the function &gtk-widget-show; is available. It only
    displays the widget, which is the argument to the function. The function &gtk-widget-show-all; displays
    the window and all the child widgets it contains. For the first simple window, this makes no difference,
    because the window has no child widgets.
   </para>
  </section>


## More about the Lisp binding to GTK