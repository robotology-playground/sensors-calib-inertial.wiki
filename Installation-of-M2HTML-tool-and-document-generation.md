### Sources
- [Matlab file exchange](https://it.mathworks.com/matlabcentral/fileexchange/31572-automatische-dokumentation-matlab-quellcodes-automatic-documentation-matlab-source-codes)
- [M2HTML documentation system overview and tutorial](https://www.artefact.tk/software/matlab/m2html/)

### Dependencies

- [graphviz](https://www.graphviz.org/)

### Installing the tools

- Download the m2html Toolbox from:
http://www.artefact.tk/software/matlab/m2html/m2html.zip
- Download and install Graphviz
- Unpack m2html toolbox and add the toolbox folder containing the `m2html.m` script to the Matlab search path:
```
addpath path/to/toolbox/parent/folder/m2html
```

### Generating the documentation

- go to `<sensors-calib-inertial_ROOT>`
- run:
```
>>> m2html('mfiles','src', 'htmldir','doc', 'recursive','on', 'global','on','template','frame', 'index','menu','graph','on');
```
- open `<sensors-calib-inertial_ROOT>/doc/html/index.html`

Refer to the tutorial https://www.artefact.tk/software/matlab/m2html/tutorial.php for more information on the command options.

### Highlight on some special features

- Parses standard MATLAB code (do not need a specific syntax for comments)
- Entirely written in MATLAB so it should work on every platform where MATLAB works (no Perl, bash, C/C++)

### Result

[index.html](https://robotology-playground.github.io/sensors-calib-inertial/doc/function-call-tree/html/index.html)
