# API
| Element            | Value to provide                                                      |
|--------------------|-----------------------------------------------------------------------|
| `commands.automatic({bowerOptions})` | Shortcut for `bower.commands.install()` or `bower.commands.update()`, see [the bower programmatic-api documentation](http://bower.io/docs/api/#programmatic-api) for more detail.<br/> You can also pass as argument an object containing some bower custom configuration, see [the bower configuration documentation](http://bower.io/docs/config/#bowerrc-specification) for more detail.|
| `commands.install({bowerOptions})`   | Shortcut for `bower.commands.install()`, see [the bower programmatic-api documentation](http://bower.io/docs/api/#programmatic-api) for more detail. <br/> You can also pass as argument an object containing some bower custom configuration, see [the bower configuration documentation](http://bower.io/docs/config/#bowerrc-specification) for more detail.|
| `commands.update({bowerOptions})`    | Shortcut for `bower.commands.update()`, see [the bower programmatic-api documentation](http://bower.io/docs/api/#programmatic-api) for more detail.<br/>You can also pass as argument an object containing some bower custom configuration, see [the bower configuration documentation](http://bower.io/docs/config/#bowerrc-specification) for more detail. |
| `commands.run([string])`             | Execute the tool clean-bower-installer action without any call to bower. So only the file copy will be executed. <br/> As argument you can give the path to the bower.json file.|
| `commands.runMin([string])`          | Execute the tool clean-bower-installer action without any call to bower. So only the file copy will be executed. Also, when the minimized file version exist, the tool will copy the file over the standard one, keeping the .min. <br/> As argument you can give the path to the bower.json file.|
| `commands.runMinR([string])`         | Execute the tool clean-bower-installer action without any call to bower. So only the file copy will be executed. Also, when the minimized file version exist, the tool will copy the file over the standard one, keeping the name specified in the bower.json file. <br/> As argument you can give the path to the bower.json file.|

## API function return
All these method use "q", then they return promise. So you can use `then()`, `.finally()`, `.done()`. See the [q documentation](https://github.com/kriskowal/q/wiki/API-Reference#promise-methods) for more details about the use of promise.

## Examples
For more examples about the use of the API or the CLI, look at the [test/test.js](https://github.com/ofrogon/cleanBowerInstaller/blob/defaultAction/test/test.js) file.
```
var cbi = require("../bin/clean-bower-installer");

/* Ex. 1: Run the API command "automatic" for a bower.json file in another folder */
cbi.automatic({cwd: "some/folder/path/relative"}).then(
    function (message) {
        // On success
    },
    function (err) {
        // On error
    }
);

/* Ex. 2: Run the API command "update" and call a method on either, the fulfilment or rejection of the 
method */
cbi.update().finally(
    function() {
        // On success or error
    }
);

/* Ex. 3: Run the API command "install" and don't care to do something on finish.*/
cbi.install();

/* Ex. 4: Execute the tool clean-bower-installer without updating the content of the bower_components folder.
Also here we only want to do an action on the tool execution failure */
cbi.run("some/folder/path/relative");
```