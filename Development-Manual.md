# Git branch structure and convention

We follows [this practice posted on stackoverflow](http://stackoverflow.com/a/6065944/2486321). We will use slash / to denote the structure in a branch name. 
* feat -- for features
* bug -- for bug fixs
* rc -- for release candidates

For example, feat/ftw means the "ftw" feature, feat/group/alias means the alias feature of group feature, and rc/frib means the frib release candidate. 

Currently, we have three special branches. The master branch contains the features tested and released on both FRIB and APS. The FRIB branch is the current FRIB production relase, and APS is that for APS. 

# Sublime Text settings

[Sublime Text](https://www.sublimetext.com/) is a text editor that supports the development requirements like styles and lint. Here is a sample user configuration file that controls the style. 
```json
{
  "color_scheme": "Packages/User/Monokai (SL).tmTheme",
  "default_line_ending": "unix",
  "ensure_newline_at_eof_on_save": true,
  "font_size": 19,
  "ignored_packages": [
    "Vintage"
  ],
  "rulers": [
    80,
    120
  ],
  "spell_check": true,
  "tab_size": 2,
  "translate_tabs_to_spaces": true,
  "trim_trailing_white_space_on_save": true,
  "word_wrap": true,
  "wrap_width": 80
}
```

Sublime Text have some powerful packages for development of node.js based Web application. Here is a list of plugins used by me. 
```json
{
  "auto_upgrade_last_run": null,
  "bootstrapped": true,
  "in_process_packages": [],
  "installed_packages": [
    "All Autocomplete",
    "CSS Format",
    "DocBlockr",
    "HTML-CSS-JS Prettify",
    "Jade",
    "Jade Snippets",
    "JsFormat",
    "MarkdownEditing",
    "Package Control",
    "Pretty JSON",
    "SublimeAStyleFormatter",
    "SublimeCodeIntel",
    "SublimeLinter",
    "SublimeLinter-contrib-eslint",
    "Surround",
    "Tag"
  ]
}
```
You can use [Package Control](https://packagecontrol.io/installation) to install and manager the packages. 