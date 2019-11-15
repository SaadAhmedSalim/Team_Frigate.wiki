 # DOCUMENTATION

In software engineering Documentation is written text or illustration that accompanies computer software or is embedded in the source code. The documentation either explains how the software operates or how to use it, and may mean different things to people in different roles.

Here,we are going to use Doxygen and XML tool for Documentation.

## Doxygen

Generate documentation from source code

Doxygen is the de facto standard tool for generating documentation from annotated C++ sources, but it also supports other popular programming languages such as C, Objective-C, C#, PHP, Java, Python, IDL (Corba, Microsoft, and UNO/OpenOffice flavors), Fortran, VHDL, Tcl, and to some extent D.

_Doxygen can help in three ways:_

    * It can generate an on-line documentation browser (in HTML) and/or an off-line reference manual (in $\mbox{\LaTeX}$) from a set of documented source files. There is also support for generating output in RTF (MS-Word), PostScript, hyperlinked PDF, compressed HTML, and Unix man pages. The documentation is extracted directly from the sources, which makes it much easier to keep the documentation consistent with the source code.
    * You can configure doxygen to extract the code structure from undocumented source files. This is very useful to quickly find your way in large source distributions. Doxygen can also visualize the relations between the various elements by means of include dependency graphs, inheritance diagrams, and collaboration diagrams, which are all generated automatically.
    * You can also use doxygen for creating normal documentation (as I did for the doxygen user manual and web-site).

### Special comment blocks

    * You can use the Javadoc style, which consist of a C-style comment block starting with two *'s, like this:
    /**
     * ... text ...
     */

    * or you can use the Qt style and add an exclamation mark (!) after the opening of a C-style comment block, as shown in this example:
    /*!
     * ... text ...
     */

    * In both cases the intermediate *'s are optional, so
    /*!
     ... text ...
    */