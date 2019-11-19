Tracking progress of Page Objects implementation via variables in .feature files

- [x] variables are delimited by two underscores: `__variable name__`
- [x] .feature files are parsed into sub-folder `parsed` in the `features` folder
- [x] the sub-folder `parsed` contains the same folder structure like the `features` folder
- [x] the `features` folder contains `pageObjects.json` with key-value pairs of variables and strings to be put in their place
- [x] onPrepare hook in wdio.conf.js uses parser function to parse the .feature files
- [ ] make sure keys in `pageObjects.json` can be defined only once
- [ ] parser function is code-reviewed by experienced developer
- [ ] there can be more than one variable on one line
- [ ] there is no warning that parsed .feature files are missing on first run
- [ ] hover over variable hints the variable key in `pageObjects.json`, Ctrl + click redirects to it
- [ ] stop tests execution if a variable isn't found in `pageObjects.json`
- [ ] inject /parsed into specs in wdio.conf.js?