### Sources
**Doxygen-with-matlab :** https://it.mathworks.com/matlabcentral/fileexchange/25925-using-doxygen-with-matlab

### Dependencies

- [Doxygen](http://www.stack.nl/~dimitri/doxygen) (version 1.5.9 or newer required (tested with version 1.7.1))(\*)
- perl (perl is shipped with Matlab, located usually in `<matlabroot>/sys/perl/win32/bin`)
- [graphviz](https://www.graphviz.org/) (version 1.8.X recommended)

### Installing the tools
- Download the [Doxygen-with-matlab](https://it.mathworks.com/matlabcentral/fileexchange/25925-using-doxygen-with-matlab) package tool and follow the installation instructions below, originally from the editor's note, added with some extra tips:
- extract the Doxyfile file from the `doxygen.zip` package and replace the default Doxyfile provided by Doxygen with the one from `doxygen.zip` (\*\*)
- extract the m2cpp.pl into any arbitrary directory `<Doxygen-with-matlab_ROOT>`

Further steps not specified in the guidelines:
- change the access rights of the `m2cpp.pl` script:
```
$chmod +x <Doxygen-with-matlab_ROOT>/m2cpp.pl
```

Additional steps for **MacOS** or **Linux** users:
- install `dos2unix` package (using your package manager) and run the converter on the script `m2cpp.pl` file, otherwise some extra characters will make the executable path invalid.
- in the `m2cpp.pl` script first lines, rename the perl executable path from `/usr/bin/perl.exe` to `/usr/bin/perl`

### Configuration of the Doxyfile

Edit the Doxyfile file (or use the DoxyWizard tool provided by Doxygen) to modify a few settings :

| Tag | Value | Description |
| --- | --- | --- |
| EXTENSION_MAPPING | .m=C++ | generate a tree-like index structure to display hierarchical information |
| FILTER_PATTERNS | *.m=<Doxygen-with-matlab_ROOT>/m2cpp.pl | use `dot` tool to generate graphs |
| PERL_PATH | path/to/perl | path to the `perl` executable in your system |
| INPUT | path/to/code | directory where your code is located. It can be an absolute or relative path (from where Doxygen is executed) |
| OUTPUT_DIRECTORY | path/to/doc | directory where you want your documentation to be generated |
| STRIP_FROM_PATH | path/to/code | directory where your code is located. Can be left empty. |

Additional settings for generating the function caller and calling trees (refer to https://github.com/robotology/idyntree/pull/116):

| Tag | Value | Description |
| --- | --- | --- |
| GENERATE_TREEVIEW | YES | generate a tree-like index structure to display hierarchical information |
| HAVE_DOT | YES | use dot tool to generate graphs |
| DOT_PATH | path/to/dot | path to the `dot` executable in your system |
| TEMPLATE_RELATIONS | YES | inheritance and collaboration graphs show the relations between templates and their instances |
| CALL_GRAPH | YES | generate a call dependency graph for every global function or class method |
| CALLER_GRAPH | YES | generate a caller dependency graph for every global function or class method |

For generating the documentation for this repo, considering the path of the source code, and assuming that the generated documents will be generated in `<sensors-calib-inertial_ROOT>/doc`, the `INPUT` and `OUTPUT_DIRECTORY` settings in the `Doxyfile` should be:

| Tag | Value |
| --- | --- |
| INPUT | `<sensors-calib-inertial_ROOT>/src` |
| OUTPUT_DIRECTORY | `<sensors-calib-inertial_ROOT>/doc/class-information` |

### Generating the documentation

- go to `<sensors-calib-inertial_ROOT>`
- run `doxygen doc/Doxyfile`
- open `<sensors-calib-inertial_ROOT>/doc/html/index.html`

### Result

[index.html](https://robotology-playground.github.io/sensors-calib-inertial/doc/class-information/html/index.html)



(\*) An enhanced version can also be found at http://mcss.mosra.cz/doxygen/#important-differences-to-stock-html-output.
(\*\*) run `doxygen -g doc/Doxyfile` for generating the default **Doxygen** configuration file.
