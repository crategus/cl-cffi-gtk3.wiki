## Installation

The first thing to do is to download the `cl-cffi-gtk3` source and to install it. The latest version is available from 
the repository at [github.com/crategus/cl-cffi-gtk3](https://github.com/crategus/cl-cffi-gtk3). The `cl-cffi-gtk3` 
library is ASDF installable and can be loaded with the command `(asdf:load-system :cl-cffi-gtk3)` from the Lisp prompt. 
The library is developed with the Lisp SBCL 2.1 on a Linux system and GTK 3.24. The library compiles and the demos run 
with Windows 10.

The minimum version requirements are GTK 3.24 and GLIB 2.56.

The `cl-cffi-gtk3` library depends on the `cl-cffi-glib`, `cl-cffi-gdk-pixbuf`, `cl-cffi-pango`, and `cl-cffi-cairo` 
libraries. The libraries are available for download at [Github Crategus](https://github.com/crategus). These libraries 
provide the Lisp bindings to the GLib, GObject, GIO, GdkPixbuf, Pango, and Cairo libraries. The libraries can be loaded 
separately with the following commands:

```
   (asdf:load-system :cl-cffi-glib)
   (asdf:load-system :cl-cffi-gdk-pixbuf)
   (asdf:load-system :cl-cffi-pango)
   (asdf:load-system :cl-cffi-cairo)
```

Please consult the ASDF documentation which is available at 
[common-lisp.net/project/asdf/](http://common-lisp.net/project/asdf/) for configuring ASDF to find your systems.

The `cl-cffi-gtk3` library depends further on the following libraries:

* CFFI

  The Common Foreign Function Interface, purports to be a portable foreign function interface for Common Lisp. 
  See [common-lisp.net/project/cffi/](http://common-lisp.net/project/cffi/).

  **Warning:** Yout must use the version 0.22.0 or newer of the CFFI library. Older versions of CFFI are no longer 
  compatible with the implementation of the `cl-cffi-gtk3` library.

* Trivial-Garbage

  Provides a portable API to finalizers, weak hash-tables and weak pointers on all major CL implementations. 
  See [common-lisp.net/project/trivial-garbage/](http://common-lisp.net/project/trivial-garbage/).

* Iterate

  Is a lispy and extensible replacement for the LOOP macro.
  See [common-lisp.net/project/iterate/](http://common-lisp.net/project/iterate/).

* Bordeaux-Threads

  Lets you write multi-threaded applications in a portable way.
  See [common-lisp.net/project/bordeaux-threads/](http://common-lisp.net/project/bordeaux-threads/).

* Closer-MOP

  Closer to MOP is a compatibility layer that rectifies many of the absent or incorrect MOP features as detected by MOP 
  Feature Tests. 
  See [common-lisp.net/project/closer/closer-mop.html](http://common-lisp.net/project/closer/closer-mop.html)

Information about the installation can be obtained with the 
[gtk:cl-cffi-gtk-build-info](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_cl-cffi-gtk-build-info.html) 
function. This is an example for the output, when calling the function from the Lisp prompt after loading the library:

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
implementation of the Lisp binding. The code of the Lisp program is shown in 
[Simple Window in Lisp](#simple-window-in-lisp).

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

The examples of this tutorial are defined in the `gtk3-example` package. You can load this package on the Lisp prompt 
and execute the examples of this tutorial. You can start the first example the following way:

```
* (asdf:load-system :gtk3-example)
T
* (gtk3-example:example-window-simple)
#<SB-THREAD:THREAD "cl-cffi-gtk main thread" RUNNING {100726C003}>
1
```

The [`gtk:within-main-loop`](http://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_within-main-loop.html) macro is a
wrapper around a GTK program. The functionality of the macro corresponds to the C `gtk_init()` and `gtk_main()` 
functions which initialize and start a GTK program. Both functions have corresponding Lisp functions. The `gtk_main()` 
function is exported as the Lisp [`gtk:main`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_main.html) function.
The corresponding Lisp function to `gtk_init()` is called internally when loading the library, but is not exported.

Already in this simple example, a signal is connected to the created window. More about signals and callback functions 
follows in [Introduction to Signal and Callbacks](#introduction-to-signals-and-callbacks). The "destroy" signal is 
emitted when the user quits the window. The 
[`g:signal-connect`](https://crategus.com/books/cl-cffi-gtk3/pages/gobject_fun_signal-connect.html) function connects a 
Lisp lambda function to this signal, which calls the 
[`gtk:leave-gtk-main`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_leave-gtk-main.html) function to destroy 
the GTK main loop. Like the 
[`gtk:within-main-loop`](http://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_within-main-loop.html) macro the 
[`gtk:leave-gtk-main`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_leave-gtk-main.html) function is special 
for the Lisp binding. It calls internally the C function `gtk_main_quit()`, but does some extra work to finish the Lisp 
program.

Only two further functions are needed in this simple example. The window is created with the
[`gtk:window-new`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-new.html) function. The `:toplevel` 
keyword tells GTK to create a toplevel window. The second 
[`gtk:widget-show-all`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-show-all.html) function displays 
the new window.

In addition to the [`gtk:widget-show-all`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-show-all.html) 
function the [`gtk:widget-show`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-show.html) function is 
available. It only displays the widget, which is the argument to the function. The 
[`gtk:widget-show-all`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-show-all.html) function displays 
the window and all the child widgets it contains. For the first simple window, this makes no difference, because the 
window has no child widgets.

## More about the Lisp binding to GTK

[Example Getting Started](#example-getting-started) shows a second implementation of the simple program discussed in 
section [Simple Window](#simple-window). The second implementation uses the fact, that all GTK widgets are internally 
represented in the Lisp binding through a Lisp class. The [`gtk:window`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_window.html)
Lisp class represents the required window, which corresponds to the `GtkWindow` C class. An instance of the
[`gtk:window`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_window.html) Lisp class can be created with the 
`make-instance` function. Furthermore, the slots of the window class can be given new values to overwrite the default 
values. These slots represent the properties of the C classes. In addition an instance has all properties of the 
inherited classes. The object hierarchy in the [cl-cffi-gtk3 API documentation](http://crategus.com/books/cl-cffi-gtk3)
shows, that the [`gtk:window`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_window.html) class inherits all 
properties of the [`gtk:widget`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_widget.html),
[`gtk:container`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_container.html), and
[`gtk:bin`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_bin.html) classes.

![Getting Started](https://github.com/crategus/cl-cffi-gtk3/blob/master/doc/image/getting-started.png "Getting Started")

In [Example Getting Started](#example-getting-started) the
[`type`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_window.html#gtk_slot_window-type) property with the 
keyword `:toplevel` creates again a toplevel window. In addition a title is set assigning the "Getting started" string 
to the [`title`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_window.html#gtk_slot_window-title) 
property and the width of the window is a little enlarged assigning the value 250 to the
[](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_window.html#gtk_slot_window-default-width) property. The 
result of the example program is shown in the figure above.

The `:toplevel` keyword is one of the values of the `GtkWindowType` enumeration in C. In the Lisp binding this
enumeration is implemented as the 
[`gtk:window-type`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_sym_window-type.html) enumeration with the two 
possible keywords `:toplevel` for `GTK_WINDOW_TOPLEVEL` and `:popup` for `GTK_WINDOW_POPUP`. Most windows are of the 
`:toplevel` type. Windows with this type are managed by the window manager and have a frame by default. Windows with 
`:popup` type are ignored by the window manager and are used to implement widgets such as menus or tooltips.

#### Example Getting Started

```
;;;; Example Getting Started - 2023-4-5

(in-package :gtk3-example)

(defun example-getting-started ()
  (gtk:within-main-loop
    (let (;; Create a toplevel window with a title and a default width.
          (window (make-instance 'gtk:window
                                 :type :toplevel
                                 :title "Getting started"
                                 :default-width 250)))
      ;; Signal handler for the window to handle the signal "destroy".
      (g:signal-connect window "destroy"
                        (lambda (widget)
                          (declare (ignore widget))
                          (gtk:leave-gtk-main)))
      ;; Show the window.
      (gtk:widget-show-all window))))
```

[Example Getting Started](#example-getting-started) shows, that the Lisp
[`gtk:window-new`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-new.html) function is not needed. The
[`gtk:window-new`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-new.html) function is internally 
implemented in the Lisp binding simply as:

```
(defun window-new (type)
  (make-instance 'window :type type))
```

To set the title of the window or to change the default width of a window the C library knows accessor functions to set 
the corresponding values. In C the title of the window is set with the `gtk_window_set_title()` function. The 
corresponding Lisp function is the 
[`gtk:window-title`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-title.html) function. Accordingly,
the default width of the window can be set in C with the `gtk_window_set_default_size()`, which sets both the default 
width and the default height. In Lisp this function is implemented as the
[`gtk:window-default-size`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-default-size.html) function.

At last, in Lisp it is possible to use the accessors of the slots to get or set the value of a widget property. The 
[`default-width`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_window.html#gtk_slot_window-default-width) and 
[`default-heigth`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_window.html#gtk_slot_window-default-height)
properties of the Lisp [`gtk:window`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_window.html) class have 
the Lisp [`gtk:window-default-width`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-default-width.html)
and [`gtk:window-default-height`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-default-height.html)
slot access functions. With these slot access functions the C function `gtk_window_set_default_size()` is implemented 
the following way in the Lisp library as the '(setf gtk-window-default-size)` function:

```
(defun (setf gtk-window-default-size) (size window)
  (destructuring-bind (width height) size
     (values (setf (gtk-window-default-width window) width)
             (setf (gtk-window-default-height window) height))))
```

As a second example the Lisp implementation of the C `gtk_window_get_default_size()` function is shown:

```
(defun gtk-window-default-size (window)
  (values (gtk-window-default-width window)
          (gtk-window-default-height window)))
```

In distinction to the C `gtk_window_get_default_size()` function, which is implemented as

```
void gtk_window_get_default_size (GtkWindow *window,
                                  gint      *width,
                                  gint      *height)
```

the Lisp implementation does not modify the arguments `width` and `height`, but returns the values.

Note the naming conventions for the translation of C accessor functions to Lisp slot access functions. C reader
functions with the `gtk_<class>_get_<property>` name get the Lisp `gtk:<class>-<property>` name and the C writer 
functions `gtk_<class>_set_<property>` are replaced by the corresponding `(setf gtk:<class>-<property>)` functions. 
That is, for example, to get the
[`title`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_window.html#gtk_slot_window-title)
property of a [`gtk:window`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_window.html) class use the
[`gtk:window-title`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-title.html) slot access function and
to set the title use the 
`(setf `[`gtk:window-title`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-title.html)`)`
slot access function.

