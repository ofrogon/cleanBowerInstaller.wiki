## How to run it
From the folder where your bower.json file is, run this command:
```
clean-bower-installer [OPTIONS] [ARGS]
```

## List of option

| Command              | Result                                                                |
|----------------------|-----------------------------------------------------------------------|
| `-i`, `--install`    | Run the command "bower install" before execute clean-bower-installer. |
| `-u`, `--update`     | Run the command "bower update" before execute clean-bower-installer.  |
| `--bower=`"path"     | By entering the relative path to the bower.json file you can run the command from a different folder than the one containing the bower.json file. ex.:`bower=some/fake/path`|
| `-m`, `--min`        | Copy .min file version first, if it don't exist it copy the standard version. |
| `-M`, `--renameMin`  | Copy .min file version first, if it don't exist it copy the standard version **and** rename the file as specified in the bower.json file (can be used to remove the .min extension). |
| `-v`, `--version`    | Display the version of the tool installed on your computer.           |
| `-V`, `--verbose`    | Return more information during the tool execution.                    |
| `-r`, `--removeAfter`| Remove the bower_components folder after tool execution.              |
| `-h`, `--help`       | Display the help and usage details.                                   |