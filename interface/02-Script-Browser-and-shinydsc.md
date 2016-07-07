## DSC Script Browser
An HTML file is generated during execution. This file incorporates the DSC script itself, as well as scripts involved in `exec` entries, for convenient browsing of the entire DSC procedure. For example,

```bash
dsc exec settings.dsc
``` 
will generate a file `settings.html`. As shown in [this sample](http://stephenslab.github.io/dsc2/vignettes/one_sample_location_winsor/settings.html) the DSC script displays in a pop-up window when you click on the link in the first line of the text. Computational routines are toggled underneath; you can click to expand and examine them.

The "dry run" mode can be used if you only want to generate the HTML for diagnostics but not running the DSC. You can append `-d` to the command, for example,

```bash
dsc exec settings.dsc -d
```
The DSC2 will generate the HTML file and quit.

## `shinydsc`
TBA: https://github.com/stephenslab/shinydsc