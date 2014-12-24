To start using clean-bower-installer in your project it is pretty easy.

1. First, you need to have bower configured for you project. To help on "How configure bower", you can see the [official bower website](http://bower.io/).
2. Second, you wil need to add the clean-bower-installer section in your bower.json file.
3. Third, you need to call the tool.

# Add the clean-bower-installer section in the bower.json file.

At first, your bower.json file look like this
```
{
    "name": "my-project",
    "version": "1.0.0",
    "main": "path/to/main.file",
    "ignore": [
        "<all the ignored files>"
    ],
    "dependencies": {
        "<a dependencie>": "<his version>",
    }
}
```

What you will need to add is the **cInstall** section. Then, the file will look like this:
```
{
    "name": "my-project",
    "version": "1.0.0",
    "main": "path/to/main.file",
    "ignore": [
        "<all the ignored files>"
    ],
    "dependencies": {
        "<a dependencie>": "<his version>",
    },
    "cInstall": {
        /*You new section!*/
    }
}
```

In the **cInstall** section, you can add X sections:
* **folder**(optionnal): Where you can specify in wich folder each file type will be copy. For help and exemples on the folder section click [here](https://github.com/ofrogon/cleanBowerInstaller/wiki/What-to-add-in-the-bower.json-file#the-folder-section).
* **option**(optionnal): Where you can setup options for the tool. For help and exemples on the option section click [here](https://github.com/ofrogon/cleanBowerInstaller/wiki/What-to-add-in-the-bower.json-file#the-option-section).
* **source**: Where you specify which files you want to copy and where you want to copy it. For help and exemples on the source section click [here](https://github.com/ofrogon/cleanBowerInstaller/wiki/What-to-add-in-the-bower.json-file#the-source-section).

So now, your bower.json file will contain at least the cInstall section and the source sub-section. For exemple here we will imagine that you have configure it to install Bootstrap with his pre-compiled sources files:
```
{
    "name": "option-test",
    "dependencies": {
        "bootstrap": "~3.2.0"
    },
    "cInstall": {
        "folder": {
            "js": "js/vendor/",
            "css": "css/",
            "otf, eot, svg, ttf, woff": "fonts/"
        },
        "option": {
            "default": {
                "folder": "public"
            }
        },
        "source": {
            "bootstrap": {
                "glyphicons-halflings-regular.*": "dist/fonts/*",
                "bootstrap.js": "dist/js/bootstrap.js",
                "bootstrap.css": "dist/css/bootstrap.css"
            }
        }
    }
}
```

That will give this file tree after execution:
```
<rootFolder>
├── bower.json
├── bower_components (create by a call to the install method,
|          this folder contain all the souces load by bower, as normal)
└── public
    ├── js
    |   └── vendor
    |       └── bootstrap.js (new)
    ├── css
    |   └── bootstrap.css (new)
    └── fonts
        ├── glyphicons-halflings-regular.eot (new)
        ├── glyphicons-halflings-regular.svg (new)
        ├── glyphicons-halflings-regular.ttf (new)
        └── glyphicons-halflings-regular.woff (new)
```

# Run clean-bower-installe
At this step, all the hard work have already been done and you have a choice, run the tool using the command line, or using the API.

## Run using the command line
This option allow you to use this tool in the must easy way. You will be able to call the tool using the command `clean-bower-instaler` from your terminal and optionnaly pass him somes arguments (to use it using the command line, we recommend to have install the tool using the global option `npm install -g clean-bower-installer`).

For information on the use of the tool in the command line, click [here](https://github.com/ofrogon/cleanBowerInstaller/wiki/CLI-use).

The command line use will execute and return some messages and state (0 for success, 1 for an error) at the end.

## Run using the API
This option give you more control on the execution of the tool, but will require more time to configure.

For information on the use of the tool from the API, click [here](https://github.com/ofrogon/cleanBowerInstaller/wiki/API-use).

**In summary**: Each API method were each methods are either synchronous or asynchronous. 
* The synchronous method were like all normal synchronous mthods.
* The asynchronous method return promise from the node module "[q](https://github.com/kriskowal/q)". So when you call them you can simply ignore the success/fail of the execution, or catch it using `.then()`, `.finally()` or `.done()`. More informations about the "q" API were available [here](https://github.com/kriskowal/q/wiki/API-Reference#core-promise-methods) on their official wiki.

# Finally
From here, you done all the work to make the tool work and had the access to all the important information for the use of this tool.

If you have questions or request about clean-bower-installer and had not found the needed information on this wiki, you can send me a mail at my e-mail address available by clicking on my [GitHub profile](https://github.com/ofrogon) or open a [Issues](https://github.com/ofrogon/cleanBowerInstaller/issues).