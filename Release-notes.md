## 0.0.1 - Alpha 1
* First module release.

## 0.0.2 - Alpha 2
* Add API.
* Remove error message when rewriting file.
* Mac compatibility restoration.
* Various bug fixes.

## 0.0.3 - Alpha 3
* Add option to get minimised version of bower dependencies.
* Add option to set a default folder for minimized files.
* Repair the CLI commands call. Before the CLI section was call as soon as we require the clean-bower-installer module, now it not (as intended).

## 0.0.4 - Alpha 4
* Add way to ignore file.
* Repair documentation (missing documentation to use the `default` option in it's new way).

## 0.0.5 - Alpha 5
* Add new command `automatic` to let clean-bower-installer automatically select between update or install action to ask bower to do.
* Now the API commands `automatically`, `install` and `update` no more return a output but execute the `run` command automatically.
* Now you can specify extension(s) to ignore when you call the `min` option.

## 0.0.6 - Alpha 6
* Hot fix for an error cause by the use of the option `ignoreExt` of `min`.
* Various regression fixes on the API.

## 0.0.7 - Alpha 7
* Add option `verbose` to display/return more information from the tool execution.
* A lot of bug fixes.
* Change most of the method to be asynchronous.
* Now, the CLI commands call the API ones.
* Add some test for the default tool actions.

## 0.0.8 - Alpha 8
* Add option `removeAfter` to delete the bower_components folder after the tool execution.

## 0.1.0 - Beta 1
* Add new tests
* Complete the wiki
* Bug fix

## 0.1.1 - Beta 2
* Bug fixes: Error in the execution of the command "automatic".
* Bug fixes: Error when execute the tool using CLI.
* Bug fixes: Error when executing the command "automatic" or "install" two times in a row.
* Bug fixes: Repair bug with option bower in CLI.