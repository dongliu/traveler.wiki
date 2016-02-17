# Git branch structure and convention

We follows [this practice posted on stackoverflow](http://stackoverflow.com/a/6065944/2486321). We will use slash / to denote the structure in a branch name. 
* feat -- for features
* bug -- for bug fixs
* rc -- for release candidates

For example, feat/ftw means the "ftw" feature, feat/group/alias means the alias feature of group feature, and rc/frib means the frib release candidate. 

Currently, we have three special branches. The master branch contains the features tested and released on both FRIB and APS. The FRIB branch is the current FRIB production relase, and APS is that for APS. 