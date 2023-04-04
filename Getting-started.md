## Installation

The first thing to do is to download the `cl-cffi-gtk3` source and to install it. The latest
version is available from the repository at [github.com/crategus/cl-cffi-gtk3](github.com/crategus/cl-cffi-gtk3). 
The `cl-cffi-gtk3` library is ASDF installable and can be loaded with the command `(asdf:load-system :cl-cffi-gtk3)` 
from the Lisp prompt. The library is developed with the Lisp SBCL 2.0 on a Linux system and GTK 3.24. Furthermore, 
the library runs successfully with Clozure Common Lisp and CLISP on Linux. The library compiles and the demos run with
Windows 10.


The minimum version requirements are GTK 3.16 and GLIB 2.48.
   </para>
   <para>
    GTK depends on the libraries GLib, GObject, GDK, GDK-Pixbuf, GIO, Pango, and Cairo. These libraries
    can be loaded separately with the following commands:
   </para>
   <programlisting>
(asdf:load-system 'cl-cffi-gtk-glib)
(asdf:load-system 'cl-cffi-gtk-gobject)
(asdf:load-system 'cl-cffi-gtk-gdk)
(asdf:load-system 'cl-cffi-gtk-gdk-pixbuf)
(asdf:load-system 'cl-cffi-gtk-gio)
(asdf:load-system 'cl-cffi-gtk-pango)
(asdf:load-system 'cl-cffi-gtk-cairo)
   </programlisting>
   <para>
    Please consult the ASDF documentation which is available at
    <ulink url="http://common-lisp.net/project/asdf/">common-lisp.net/project/asdf/</ulink>
    for configuring ASDF to find your systems.
   </para>
   <para>
    The <code>cl-cffi-gtk</code> library depends further on the following libraries:
   </para>
   <variablelist>
    <varlistentry>
     <term>CFFI</term>
     <listitem>
      <para>
       the Common Foreign Function Interface, purports to be a portable foreign function interface for
       Common Lisp.
       See <ulink url="http://common-lisp.net/project/cffi/">common-lisp.net/project/cffi/</ulink>.
      </para>
      <para>
       <emphasis>Warning:</emphasis> Yout must use the version 0.11.2 or newer of the CFFI library.
       Older versions of CFFI are no longer compatible with the implementation of <code>cl-cffi-gtk</code>.
      </para>
     </listitem>
    </varlistentry>
    <varlistentry>
     <term>Trivial-Garbage</term>
     <listitem>
      <para>
       provides a portable API to finalizers, weak hash-tables and weak pointers on all major CL
       implementations. See <ulink url="http://common-lisp.net/project/trivial-garbage/">
       common-lisp.net/project/trivial-garbage</ulink>.
      </para>
     </listitem>
    </varlistentry>
    <varlistentry>
     <term>Iterate</term>
     <listitem>
      <para>
       is a lispy and extensible replacement for the LOOP macro.
       See <ulink url="http://common-lisp.net/project/iterate/">common-lisp.net/project/iterate/</ulink>.
      </para>
     </listitem>
    </varlistentry>
    <varlistentry>
     <term>Bordeaux-Threads</term>
     <listitem>
      <para>
       lets you write multi-threaded applications in a portable way.
       See <ulink url="http://common-lisp.net/project/bordeaux-threads/">
       common-lisp.net/project/bordeaux-threads/</ulink>.
      </para>
     </listitem>
    </varlistentry>
    <varlistentry>
     <term>Closer-MOP</term>
     <listitem>
      <para>
       Closer to MOP is a compatibility layer that rectifies many of the absent or incorrect MOP features as
       detected by MOP Feature Tests. See
       <ulink url="http://common-lisp.net/project/closer/closer-mop.html">
       common-lisp.net/project/closer/closer-mop.html</ulink>.
      </para>
     </listitem>
    </varlistentry>
   </variablelist>
   <para>
    Information about the installation can be obtained with the function &cl-cffi-gtk-build-info;. This is an
    example for the output, when calling the function from the Lisp prompt after loading the library:
   </para>
   <programlisting>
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
   </programlisting>
  </section>


## Simple Window

   The `cl-cffi-gtk3` source distribution contains the complete source to all of the examples used
   in this tutorial. To begin the introduction to GTK, the output of the simplest program possible is shown
   in <xref linkend="figure-window-simple"/>.

   ![Simple Window](/doc/image/window-simple.png)

   <figure id="figure-window-simple">
    <title>Simple Window</title>
    <mediaobject>
     <imageobject>
      <imagedata fileref="figures/window-simple.png" format="png"></imagedata>
     </imageobject>
    </mediaobject>
   </figure>

   <para>
    The program creates a 200 x 200 pixel window. In this case the window has the default title "sbcl". The
    window can be sized and moved. First in <xref linkend="example-window-simple-c"/> the C program of the
    <ulink url="http://developer.gnome.org/gtk3/3.14/gtk-getting-started.html#id-1.2.3.3"> GTK 3 Reference
    Manual (Version 3.14)</ulink> is presented to show the close connection between the C library and the
    implementation of the Lisp binding. The code of the Lisp program is shown in
    <xref linkend="example-window-simple"/>.
   </para>

   <example id="example-window-simple-c">
    <title>Simple window in C</title>
    <programlisting>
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
    </programlisting>
   </example>
   <example id="example-window-simple">
    <title>Simple Window in Lisp</title>
    <programlisting xmlns:xi="http://www.w3.org/2001/XInclude">
<xi:include href="../demo/gtk-example/window-simple.lisp" parse="text"/>
    </programlisting>
   </example>

   <para>
    The examples of this tutorial are defined in the package <code>:gtk-example</code>. The package
    <code>:gtk-example</code> includes the symbols from the packages <code>:gtk</code> for GTK,
    <code>:gdk</code> for GDK, <code>:gdk-pixbuf</code> for GDK-Pixbuf, <code>:gobject</code> for GObject,
    <code>:glib</code> for GLib, <code>:gio</code> for GIO, <code>:pango</code> for Pango, and
    <code>:cairo</code> for Cairo. Most of the symbols of the included packages are not needed for the first
    simple examples, but we include all packages so later no symbol is missing.
   </para>
   <para>
    You can load this package on the Lisp prompt and execute the examples of this tutorial. You can start the
    first example the following way:
   </para>
   <programlisting>
* (asdf:load-system :gtk-example)
T
* (gtk-example:example-window-simple)
#&lt;SB-THREAD:THREAD "cl-cffi-gtk main thread" RUNNING {10040EEB83}&gt;
1
*
   </programlisting>
   <para>
    The macro &within-main-loop; is a wrapper around a GTK program. The functionality of the macro corresponds
    to the C functions <code>gtk_init()</code> and <code>gtk_main()</code> which initialize and start a GTK
    program. Both functions have corresponding Lisp functions. The function <code>gtk_main()</code> is
    exported as the Lisp function &gtk-main;. The corresponding Lisp function to <code>gtk_init()</code> is
    called internally when loading the library, but is not exported.
   </para>
   <para>
    Already in this simple example, a signal is connected to the created window. More about signals and
    callback functions follows in <xref linkend="Introduction_to_Signals_and_Callbacks"/>. The "destroy"
    signal is emitted when the user quits the window. The function &g-signal-connect; connects a Lisp
    lambda function to this signal, which calls the function &leave-gtk-main; to destroy the GTK main loop.
    Like the macro &within-main-loop; the function &leave-gtk-main; is special for the Lisp binding. It calls
    internally the C function <code>gtk_main_quit()</code>, but does some extra work to finish the Lisp
    program.
   </para>
   <para>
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