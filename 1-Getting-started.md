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
window can be sized and moved. First in [Example Simple Window in C](#example-simple-window-in-c) the C program of the
GTK 3 Reference Manual (Version 3.14) is presented to show the close connection between the C library and the
implementation of the Lisp binding. The code of the Lisp program is shown in 
[Example Simple Window in Lisp](#example-simple-window-in-lisp).

#### Example Simple window in C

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

#### Example Simple Window in Lisp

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

## More about the Lisp binding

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
(defun (setf window-default-size) (size window)
  (destructuring-bind (width height) size
     (values (setf (window-default-width window) width)
             (setf (window-default-height window) height))))
```

As a second example the Lisp implementation of the C `gtk_window_get_default_size()` function is shown:

```
(defun window-default-size (window)
  (values (window-default-width window)
          (window-default-height window)))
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

## Hello World in GTK

Now a program with a button is presented. Again the C program from the GTK 3 Reference Manual (version 3.14) is shown
first in [Example Hello World in C](example-hellow-world-in-c) to illustrate the differences between a C and a Lisp 
implementation.

#### Example Hello World in C

```
#include <gtk/gtk.h>

/* This is a callback function. The data arguments are ignored
 * in this example. More on callbacks below. */
static void hello( GtkWidget *widget, gpointer data )
{
    g_print ("Hello World\n");
}

static gboolean delete_event( GtkWidget *widget,
                              GdkEvent  *event,
                              gpointer   data )
{
    /* If you return FALSE in the "delete-event" signal handler,
     * GTK will emit the "destroy" signal. Returning TRUE means
     * you don't want the window to be destroyed.
     * This is useful for popping up 'are you sure you want to quit?'
     * type dialogs. */

    g_print ("delete event occurred\n");

    /* Change TRUE to FALSE and the main window will be destroyed with
     * a "delete-event". */

    return TRUE;
}

/* Another callback */
static void destroy( GtkWidget *widget, gpointer data )
{
    gtk_main_quit ();
}

int main( int argc, char *argv[] )
{
    /* GtkWidget is the storage type for widgets */
    GtkWidget *window;
    GtkWidget *button;

    /* This is called in all GTK applications. Arguments are parsed
     * from the command line and are returned to the application. */
    gtk_init (&#x26;argc, &#x26;argv);

    /* create a new window */
    window = gtk_window_new (GTK_WINDOW_TOPLEVEL);

    /* When the window is given the "delete-event" signal (this is given
     * by the window manager, usually by the "close" option, or on the
     * titlebar), we ask it to call the delete_event () function
     * as defined above. The data passed to the callback
     * function is NULL and is ignored in the callback function. */
    g_signal_connect (window, "delete-event",
		      G_CALLBACK (delete_event), NULL);

    /* Here we connect the "destroy" event to a signal handler.
     * This event occurs when we call gtk_widget_destroy() on the window,
     * or if we return FALSE in the "delete-event" callback. */
    g_signal_connect (window, "destroy",
		      G_CALLBACK (destroy), NULL);

    /* Sets the border width of the window. */
    gtk_container_set_border_width (GTK_CONTAINER (window), 10);

    /* Creates a new button with the label "Hello World". */
    button = gtk_button_new_with_label ("Hello World");

    /* When the button receives the "clicked" signal, it will call the
     * function hello() passing it NULL as its argument.  The hello()
     * function is defined above. */
    g_signal_connect (button, "clicked",
		      G_CALLBACK (hello), NULL);

    /* This will cause the window to be destroyed by calling
     * gtk_widget_destroy(window) when "clicked".  Again, the destroy
     * signal could come from here, or the window manager. */
    g_signal_connect_swapped (button, "clicked",
			      G_CALLBACK (gtk_widget_destroy),
                              window);

    /* This packs the button into the window (a gtk container). */
    gtk_container_add (GTK_CONTAINER (window), button);

    /* The final step is to display this newly created widget. */
    gtk_widget_show (button);

    /* and the window */
    gtk_widget_show (window);

    /* All GTK applications must have a gtk_main(). Control ends here
     * and waits for an event to occur (like a key press or
     * mouse event). */
    gtk_main ();

    return 0;
}
```

Now, the Lisp implementation is presented in [Example Hello World](example-hello-world). One difference is, that the 
`make-instance` function is used to create the window and the button. Another point is, that the definition of separate 
callback functions is avoided. The callback functions are short, implemented through Lisp `lambda` functions and are 
passed as the third argument to the 
[`g:signal-connect`](https://crategus.com/books/cl-cffi-gtk3/pages/gobject_fun_signal-connect.html) function. More about
signals and callback functions follows in [Introduction to Signals and Callbacks](#introduction-to-signal-and-callbacks).

![Hello World](https://github.com/crategus/cl-cffi-gtk3/blob/master/doc/image/hello-world.png "Hello World")

In [Example Hello World](example-hello-world) a border with a width of 12 is added to the window setting the
[`border-width`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_container.html#gtk_slot_container-border-width)
property when creating the window with the `make-instance` function. The C implementation uses the 
`gtk_container_set_border_width()` which is available in Lisp as the
[`gtk:container-border-width`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_container-border-width.html)
slot access function. The 
[`border-width`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_container.html#gtk_slot_container-border-width) 
property is inherited from the C `GtkContainer` class, which in the Lisp library is represented through the Lisp
[`gtk:container`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_container.html) class. Therefore, the slot 
access function has the prefix `gtk_container` in C and `gtk:container` in Lisp. A full list of properties of the 
`GtkContainer` class is available from the 
[`gtk:container`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_container.html) documentation.

#### Example Hello World

```
;;;; Example Hello World - 2023-4-5

(in-package :gtk3-example)

(defun example-hello-world ()
  (gtk:within-main-loop
    (let (;; Create a toplevel window, set a border width.
          (window (make-instance 'gtk:window
                                 :type :toplevel
                                 :title "Hello World"
                                 :default-width 250
                                 :border-width 12))
          ;; Create a button with a label.
          (button (make-instance 'gtk:button
                                 :label "Hello World")))
      ;; Signal handler for the button to handle the signal "clicked".
      (g:signal-connect button "clicked"
                        (lambda (widget)
                          (declare (ignore widget))
                          (format t "Hello world.~%")
                          (gtk:widget-destroy window)))
      ;; Signal handler for the window to handle the signal "destroy".
      (g:signal-connect window "destroy"
                        (lambda (widget)
                          (declare (ignore widget))
                          (gtk:leave-gtk-main)))
      ;; Signal handler for the window to handle the signal "delete-event".
      (g:signal-connect window "delete-event"
                        (lambda (widget event)
                          (declare (ignore widget event))
                          (format t "Delete Event Occured.~%")
                          gdk:+gdk-event-stop+))
      ;; Put the button into the window.
      (gtk:container-add window button)
      ;; Show the window and the button.
      (gtk:widget-show-all window))))
```

An attentive reader notes that in distinction to the C implementation the
[`gtk:widget-show`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-show.html) function is not called for 
every single widget, which are in [Example Hello World](#example-hello-world) the window and the button. Instead the 
[`gtk:widget-show-all`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-show-all.html) function is used to 
display the window with all including widgets.

The [`gtk:widget-destroy`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-destroy.html) function takes as 
an argument any widget and destroys it. In the above example this function is called by the signal handler for the 
button. When the button is clicked by the user, the "clicked" signal is catched by the signal handler, which causes a 
call of the [`gtk:widget-destroy`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-destroy.html) function 
for the toplevel window. Now the toplevel window receives the "destroy" signal, which is handled by a signal handler of 
the toplevel window. This signal handler calls the 
[`gtk:leave-gtk-main`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_leave-gtk-main.html) function, which stops 
the event loop and finishes the application.

A second signal handler is connected to the toplevel window to catch the "delete-event" signal. The "delete-event" 
signal occurs, when the user or the window manager tries to close the window. In this case, the signal handler prints a 
message on the console. Because the value of the
[`gdk:+gdk-event-stop+`](https://crategus.com/books/cl-cffi-gtk3/pages/gdk_var_+gdk-event-stop+.html) constant is *true*
the signal handler stops the handling of the signal and the window is not closed, but the execution of the application 
is continued. To close the window, the user has to press the button in this example. There is a second
[`gdk:+gdk-event-propagate+`](https://crategus.com/books/cl-cffi-gtk3/pages/gdk_var_+gdk-event-propagate+.html) constant
which is used to make sure that the propagation of the event is continued. At last, the
[`gtk:container-add`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_container-add.html) function is used to put 
the button into the toplevel window. [Packing Widgets](packing-widgets) shows how it is possible to put more than one 
widget into a window.

## Introduction to Signals and Callbacks

GTK is an event driven toolkit, which means GTK will sleep until an event occurs and control is passed to the 
appropriate function. This passing of control is done using the idea of "signals". Note that these signals are not the 
same as the Unix system signals, and are not implemented using them, although the terminology is almost identical. When 
an event occurs, such as the press of a mouse button, the appropriate signal will be "emitted" by the widget that was 
pressed. This is how GTK does most of its useful work. There are signals that all widgets inherit, such as the "destroy" 
signal, and there are signals that are widget specific, such as the "toggled" signal on a toggle button.

To make a button perform an action, a signal handler is set up to catch these signals and to call the appropriate 
function. This is done in the C GTK library by using a function such as

```
gulong g_signal_connect( gpointer      *object,
                         const gchar   *name,
                         GCallback     func,
                         gpointer      func_data );
```

where the first argument is the widget which will be emitting the signal, and the second the name of the signal to 
catch. The third is the function to be called when the signal is caught, and the fourth, the data to have passed to this 
function.

The function specified in the third argument is called a "callback function", and is for a C program of the form

```
void callback_func( GtkWidget *widget,
                    ... /* other signal arguments */
                    gpointer   callback_data );
```
   
where the first argument will be a pointer to the widget that emitted the signal, and the last a pointer to the data 
given as the last argument to the C function <code>g_signal_connect()</code> as shown above. Note that the above form 
for a signal callback function declaration is only a general guide, as some widget specific signals generate different 
calling parameters.

This mechanism is realized in Lisp with a similar
[`g:signal-connect`](https://crategus.com/books/cl-cffi-gtk3/pages/gobject_fun_signal-connect.html) function which has 
the `widget`, `name`, and `func` arguments. In distinction from C the Lisp
[`g:signal-connect`](https://crategus.com/books/cl-cffi-gtk3/pages/gobject_fun_signal-connect.html) function has not the 
`func_data` argument. The functionality of passing data to a callback function can be realized with the help of a 
`lambda` function in Lisp.

As an example the following code shows a typical C implementation which is used in the Hello World program.

```
g_signal_connect (window, "destroy", G_CALLBACK (destroy), NULL);
```

This is the corresponding callback function which is called when the "destroy" event occurs.

```
static void destroy (GtkWidget *widget, gpointer data)
{
    gtk_main_quit ();
}
```

In the corresponding Lisp implementation we simply declare a `lambda` function as a callback function which is passed as 
the third argument.

```
(g:signal-connect window "destroy"
                  (lambda (widget)
                    (declare (ignore widget))
                    (gtk:leave-gtk-main)))
```

If it is necessary to have a separate function which needs user data, the following implementation is possible

```
(defun separate-event-handler (widget arg1 arg2 arg3)
  [ here is the code of the event handler ] )

(g:signal-connect window "destroy"
                  (lambda (widget)
                    (separate-event-handler widget arg1 arg2 arg3)))
```

If no extra data is needed, but the callback function should be separated out than it is also possible to implement 
something like

```
(g:signal-connect window "destroy" #'separate-event-handler)
```

## Upgraded Hello World

[Example Upgraded Hello World](#example-upgraded-hello-world) shows a slightly improved Hello World with better examples 
of callback functions. This will also introduce the next topic, packing widgets. First, the C program is shown in
[Example Upgraded Hello World in C](example-upgraded-hello-world-in-c).

![Upgraded Hello World](https://github.com/crategus/cl-cffi-gtk3/blob/master/doc/image/hello-world-upgraded.png "Upgraded Hello World")

#### Upgraded Hello World in C

```
#include <gtk/gtk.h>

/* Our new improved callback.  The data passed to this function
 * is printed to stdout. */
static void callback( GtkWidget *widget, gpointer data )
{
    g_print ("Hello again - %s was pressed\n", (gchar *) data);
}

/* another callback */
static gboolean delete_event( GtkWidget *widget,
                              GdkEvent  *event,
                              gpointer   data )
{
    gtk_main_quit ();
    return FALSE;
}

int main( int argc, char *argv[] )
{
    /* GtkWidget is the storage type for widgets */
    GtkWidget *window;
    GtkWidget *button;
    GtkWidget *box1;

    /* This is called in all GTK applications. Arguments are parsed
     * from the command line and are returned to the application. */
    gtk_init (&#x26;argc, &#x26;argv);

    /* Create a new window */
    window = gtk_window_new (GTK_WINDOW_TOPLEVEL);

    /* This is a new call, which just sets the title of our
     * new window to "Hello Buttons!" */
    gtk_window_set_title (GTK_WINDOW (window), "Hello Buttons!");

    /* Here we just set a handler for delete_event that immediately
     * exits GTK. */
    g_signal_connect (window, "delete-event",
		      G_CALLBACK (delete_event), NULL);

    /* Sets the border width of the window. */
    gtk_container_set_border_width (GTK_CONTAINER (window), 10);

    /* We create a box to pack widgets into.  This is described in detail
     * in the "packing" section. The box is not really visible, it
     * is just used as a tool to arrange widgets. */
    box1 = gtk_hbox_new (FALSE, 0);

    /* Put the box into the main window. */
    gtk_container_add (GTK_CONTAINER (window), box1);

    /* Creates a new button with the label "Button 1". */
    button = gtk_button_new_with_label ("Button 1");

    /* Now when the button is clicked, we call the "callback" function
     * with a pointer to "button 1" as its argument */
    g_signal_connect (button, "clicked",
		      G_CALLBACK (callback), (gpointer) "button 1");

    /* Instead of gtk_container_add, we pack this button into the invisible
     * box, which has been packed into the window. */
    gtk_box_pack_start (GTK_BOX(box1), button, TRUE, TRUE, 0);

    /* Always remember this step, this tells GTK that our preparation for
     * this button is complete, and it can now be displayed. */
    gtk_widget_show (button);

    /* Do these same steps again to create a second button */
    button = gtk_button_new_with_label ("Button 2");

    /* Call the same callback function with a different argument,
     * passing a pointer to "button 2" instead. */
    g_signal_connect (button, "clicked",
		      G_CALLBACK (callback), (gpointer) "button 2");

    gtk_box_pack_start(GTK_BOX (box1), button, TRUE, TRUE, 0);

    /* The order in which we show the buttons is not really important, but I
     * recommend showing the window last, so it all pops up at once. */
    gtk_widget_show (button);

    gtk_widget_show (box1);

    gtk_widget_show (window);

    /* Rest in gtk_main and wait for the fun to begin! */
    gtk_main ();

    return 0;
}
```

The Lisp implementation in [Example Upgraded Hello World] tries to be close to the C program. Therefore, the window and 
the box are created with the
[`gtk:window-new`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-new.html) and
[`gtk:box-new`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_box-new.html) functions. Various properties like 
the title of the window, the default size or the border width are set with the 
[`gtk:window-title`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-title.html),
[`gtk:window-default-size`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_window-default-size.html) and 
[`gtk:container-border-width`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_container-border-width.html) 
functions. As described for [Example Hello World](example-hello-world) the
[`gtk:widget-show-all`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-show-all.html) function is used to 
display the window including all child widgets.

One main difference of the Lisp implementation is the use of the function &gtk-box-new; with an`:horizontal` argument 
to create a horizontal box. The `GtkHBox` widget which is used in the C implementation is deprecated and is replaced by 
the `GtkBox` widget with the 
[`orientation`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_orientable.html#gtk_slot_orientable-orientation) 
property. The `:horizontal` argument is one of the values of the
[`gtk:orientation`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_sym_orientation.html) enumeration. More about 
boxes and their usages follows in [Packing Widgets](#packing-widgets).

#### Example Upgraded Hello World

```
;;;; Example Upgraded Hello World - 2023-4-5

(in-package :gtk3-example)

(defun example-hello-world-upgraded ()
  (gtk:within-main-loop
    (let ((window (gtk:window-new :toplevel))
          (box (gtk:box-new :horizontal 6))
          (button  nil))
      (g:signal-connect window "destroy"
                        (lambda (widget)
                          (declare (ignore widget))
                          (gtk:leave-gtk-main)))
      (setf (gtk:window-title window) "Hello Buttons")
      (setf (gtk:window-default-size window) '(250 75))
      (setf (gtk:container-border-width window) 12)
      (setf button (gtk:button-new-with-label "Button 1"))
      (g:signal-connect button "clicked"
                        (lambda (widget)
                          (declare (ignore widget))
                          (format t "Button 1 pressed.~%")))
      (gtk:box-pack-start box button :expand t :fill t :padding 0)
      (setf button (gtk:button-new-with-label "Button 2"))
      (g:signal-connect button "clicked"
                        (lambda (widget)
                          (declare (ignore widget))
                          (format t "Button 2 pressed.~%")))
      (gtk:box-pack-start box button :expand t :fill t :padding 0)
      (gtk:container-add window box)
      (gtk:widget-show-all window))))
```

The second implementation in [Example Lispy Upgraded Hello World](#example-lispy-upgraded-hello-world) makes more use 
of a Lisp style. The window is created with the Lisp `make-instance` function. All desired properties of the window are 
initialized by assigning values to the slots of the 
[`gtk:window`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_window.html) and 
[`gtk:box`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_box.html) classes. The Lisp implementation uses a 
lot keywords arguments with default values for long lists of arguments. In this example the `expand`, `fill`, and 
`padding` keyword arguments of the 
[`gtk:box-pack-start`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_box-pack-start.html) function take default 
values. In future examples of this tutorial the style shown in this example is preferred. Furthermore, the C code is no 
longer presented for comparison.

#### Example Lispy Upgraded Hello World

```
;;;; Example Upgraded Hello World - 2023-4-5
;;;;
;;;; A second, more Lisp like implementation.

(in-package :gtk3-example)

(defun example-hello-world-upgraded-2 ()
  (gtk:within-main-loop
    (let ((window (make-instance 'gtk:window
                                 :type :toplevel
                                 :title "Hello Buttons"
                                 :default-width 250
                                 :default-height 75
                                 :border-width 12))
          (box (make-instance 'gtk:box
                              :orientation :horizontal
                              :spacing 6)))
      (g:signal-connect window "destroy"
                        (lambda (widget)
                          (declare (ignore widget))
                          (gtk:leave-gtk-main)))
      (let ((button (gtk:button-new-with-label "Button 1")))
        (g:signal-connect button "clicked"
                          (lambda (widget)
                            (declare (ignore widget))
                            (format t "Button 1 pressed.~%")))
        (gtk:box-pack-start box button))
      (let ((button (gtk:button-new-with-label "Button 2")))
        (g:signal-connect button "clicked"
                          (lambda (widget)
                            (declare (ignore widget))
                            (format t "Button 2 pressed.~%")))
        (gtk:box-pack-start box button))
      (gtk:container-add window box)
      (gtk:widget-show-all window))))
```

## Drawing in response to input

Many widgets, like buttons, do all their drawing themselves. You just tell them the label you want to see, and they 
figure out what font to use, draw the button outline and focus rectangle, etc. Sometimes, it is necessary to do some 
custom drawing. In that case, a 
[`gtk:drawing-area`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_class_drawing-area.html) widget might be the 
right widget to use. It offers a canvas on which you can draw by connecting to the "draw" signal.

![Drawing in response to input](https://github.com/crategus/cl-cffi-gtk3/blob/master/doc/image/drawing-area-input.png "Drawing in response to input")

The contents of a widget often need to be partially or fully redrawn, e.g. when another window is moved and uncovers 
part of the widget, or when the window containing it is resized. It is also possible to explicitly cause part or all of 
the widget to be redrawn, by calling the 
[`gtk:widget-queue-draw`](https://crategus.com/books/cl-cffi-gtk3/pages/gtk_fun_widget-queue-draw.html) function or its 
variants. GTK takes care of most of the details by providing a ready-to-use Cairo context to the "draw" signal handler.

The following example shows a "draw" signal handler. It is a more complicated than the previous examples, since it also 
demonstrates input event handling by means of "button-press" and "motion-notify" handlers.

#### Example Drawing in response to input

```
;;;; Example Drawing in response to input - 2023-4-5

(in-package :gtk3-example)

(defun example-drawing-area-input (&optional application)
  (gtk:within-main-loop
    (let ((surface nil)
          (window (make-instance 'gtk:window
                                 :title "Example Drawing"
                                 :type :toplevel
                                 :application application))
          (area (make-instance 'gtk:drawing-area
                               :width-request 320
                               :height-request 240)))
      (g:signal-connect window "destroy"
                        (lambda (widget)
                          (declare (ignore widget))
                          (gtk:leave-gtk-main)))
      ;; Signals used to handle the backing surface
      (g:signal-connect area "draw"
         (lambda (widget cr)
           (declare (ignore widget))
           (let ((cr (gobject:pointer cr)))
             (cairo:set-source-surface cr surface 0.0 0.0)
             (cairo:paint cr)
             (cairo:destroy cr)
             gdk:+gdk-event-propagate+)))
      (g:signal-connect area "configure-event"
         (lambda (widget event)
           (declare (ignore event))
           (when surface
             (cairo:surface-destroy surface))
           (setf surface
                 (gdk:window-create-similar-surface
                                 (gtk:widget-window widget)
                                 :color
                                 (gtk:widget-allocated-width widget)
                                 (gtk:widget-allocated-height widget)))
           ;; Clear surface
           (let ((cr (cairo:create surface)))
             (cairo:set-source-rgb cr 1.0 1.0 1.0)
             (cairo:paint cr)
             (cairo:destroy cr))
           (format t "leave event 'configure-event'~%")
           gdk:+gdk-event-stop+))
      ;; Event signals
      (g:signal-connect area "motion-notify-event"
         (lambda (widget event)
           (format t "MOTION-NOTIFY-EVENT ~A~%" event)
           (when (member :button1-mask (gdk:event-motion-state event))
             (let ((cr (cairo:create surface))
                   (x (gdk:event-motion-x event))
                   (y (gdk:event-motion-y event)))
               (cairo:rectangle cr (- x 3.0) (- y 3.0) 6.0 6.0)
               (cairo:fill cr)
               (cairo:destroy cr)
               (gtk:widget-queue-draw-area widget
                                           (truncate (- x 3.0))
                                           (truncate (- y 3.0))
                                           6
                                           6)))
           ;; We have handled the event, stop processing
           +gdk-event-stop+))
      (g:signal-connect area "button-press-event"
         (lambda (widget event)
           (format t "BUTTON-PRESS-EVENT ~A~%" event)
           (if (= 1 (gdk:event-button-button event))
               (let ((cr (cairo:create surface))
                     (x (gdk:event-button-x event))
                     (y (gdk:event-button-y event)))
                 (cairo:rectangle cr (- x 3.0) (- y 3.0) 6.0 6.0)
                 (cairo:fill cr)
                 (cairo:destroy cr)
                 (gtk:widget-queue-draw-area widget
                                             (truncate (- x 3.0))
                                             (truncate (- y 3.0))
                                             6
                                             6))
               ;; Clear surface
               (let ((cr (cairo:create surface)))
                 (cairo:set-source-rgb cr 1.0 1.0 1.0)
                 (cairo:paint cr)
                 (cairo:destroy cr)
                 (gtk:widget-queue-draw widget)))))
      (gtk:widget-add-events area
                             '(:button-press-mask
                               :pointer-motion-mask))
      (gtk:container-add window area)
      (gtk:widget-show-all window))))
```
