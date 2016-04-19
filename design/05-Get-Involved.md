# Contribute to DSC2 wiki
## Edit existing pages
You are more than welcome to fix typos, re-phrase sentences or add new sections to an existing
page as you see fit. To do so, simply click on the `Edit` button on the upper right corner of the
page you are viewing and start editing. You can use `Preview` to check on your edits before you click
on `Save Page`.
## Update sidebar
If you have added new sections or deleted existing sections, you may want to update the sidebar content.
We do not edit sidebar manually. Instead, after you saved your edits you need to clone the wiki repository:
```
git clone https://github.com/stephenslab/dsc2/wiki.git
```
and execute the `UpdateSidebar` script:
```
./UpdateSidebar
```
This will automatically update sidebars to reflect your input.
## Create a new page
Although it is possible to create a new page directly on the wiki site in your browser, 
**you should not!** Instead you need to clone the repository and create the page under an
appropriate directory, commit it, and on the web browser you locate that page to edit. 
Currently there are four directories corresponding to the four parts
of this wiki: 

* `design`: Design & Syntax
* `interface`: Command Interface
* `vignettes`: Mini Course
* `setup`: Setup Guide

When you add a new page to these directories, please follow our page naming convention:

* a page name should start with a two digit integer followed by a phrase which will be 
the wiki page title and link address. It must be **capitalized** words connected by `-`, 
and has a markdown suffix `.md`. 

For example `05-Get-Involved.md` will generate a page https://github.com/stephenslab/dsc2/wiki/05-Get-Involved on the wiki site.

To create the page, for example `05-Get-Involved` under "Design & Syntax":
```
cd design
touch 05-Get-Involved.md
git commit -am "update wiki"
git push
```

Then open https://github.com/stephenslab/dsc2/wiki/05-Get-Involved on the browser, you should see a blank page
with the title "05 Get Involved". You can then edit it as previously instructed.

**Note: It is important to number the page properly because it will be used to order the entries in sidebars**.


# Feedback
We want to hear your comments and critics on the DSC2 design and implementation! If you have an idea that may improve DSC2 design, or need a feature in your research which DSC2 currently does not support, please submit a [ticket](https://github.com/stephenslab/dsc2/issues) to detail your thoughts. If you want to report a bug please also open a [ticket](https://github.com/stephenslab/dsc2/issues), ideally with an attachment of your DSC2 script or part of it as long as it reproduces the issue.

We also welcome contributions from you! You can [fork](https://help.github.com/articles/fork-a-repo/) the repo on github, test it out on your computer and make possible improvements, then send us a [pull request](https://help.github.com/articles/fork-a-repo/).