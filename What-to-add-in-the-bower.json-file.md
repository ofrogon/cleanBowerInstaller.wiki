1. The main section you need to add to your bower.json file his **cInstall**
2. Then you have to add the section **source** and optionally **folder** and **option** sub-sections under cInstall.

This will look like this:
```
{
    <bower stuff>
    "cInstall": {
        "folder": {
            <optional section>
        },
        "option": {
            <optional section>
        },
        "source": {
            <required section>
        }
    }
}
```
## The folder section
In this section you can specify a folder (relative to the default folder is specified) from where some file extension will be copied under.

You can specified on or multiple extension, separate by comma.

Format:
`"<extension>": "<folder>"` or
`"<ext1, ext2, ...>": "<folder>"`

For example, see any of the examples in the [example](https://github.com/ofrogon/cleanBowerInstaller/wiki/Examples) section.

## The option section
These elements can be set in the cInstall.option section of the *bower.json* file.

| Element           | Value to provide                                                      |
|-------------------|-----------------------------------------------------------------------|
| `default`         | Object. <br/> **Option 1**: `folder`, string, give there the folder from where you want your entire files to be copied relative to. (default value: `.`)<br/> **Option 2**: `minFolder`, string, write here where you want all your minimized files version to be copied relative to. This folder will be use only if the module was executed with the `min > get` option at true.<br/>Ex: `"option": {"default": {"folder": "public", "minFolder": "packages/prod/public"}}'` |
| `min`             | Object. <br/> **Option 1**: `get`, boolean, if true get the minimise file version. <br/>**Option 2**: `rename`, boolean, if true rename the file as specified in the bower.json file. If `get` value is false, the value of `rename` will be ignored.<br/>**Option 3**: `ignoreExt`, array of string, each extensions list in this array will be ignored when the `min` option is use.<br/>*By default these two values are false.* <br/>Ex 1: `"min": {"get": true, "rename": false}` is the equivalent of the CLI `clean-bower-installer -m`<br/>Ex 2: `"min": {"get": true, "rename": true}` is the equivalent of the CLI `clean-bower-installer -M`<br/>Ex 3: `"min": {"ignoreExt": ["less"]}` can be used to ignore all less files when you use the `min` option.|
| `verbose`         | Boolean (default value: **false**) <br/> Return more information from the tool execution. |
| `removeAfter`     | Boolean (default value: **false**) <br/> If true, remove the bower_components folder after the tool execution. |

## The source section
In this section, you will need to list the entire library you want clean-bower-installer to copy. All of this in this format:
```
"<the library name>": {
   "<file name>": "<where to find it in the bower library folder relative to the folder using the same name as the library>"
}
```
### The options
#### Use of pattern to specify the files you want
The tool clean-bower-installer use the lib [Glob](https://github.com/isaacs/node-glob), so you can specify patterns as `<file source>` or `<file name>` to englobe multiple files.

See the [Glob documentation](https://github.com/isaacs/node-glob#usage) for help on how to use patterns or see [that example](https://github.com/ofrogon/cleanBowerInstaller/wiki/Examples#with-some-option) for a quick look on the use of pattern.

#### Use a specific folder for the file
You can specify a specific folder for a file listed in you library by adding after his name the character **#**. This folder can be:
* Relative to his normal path. ex: `<fileName>#<relativePath>`
* Relative from the "default" folder (or the root folder if no default folder his specified) using a "/" after the **#** character. ex: `<fileName>#/<relativePath>`

See [that example](https://github.com/ofrogon/cleanBowerInstaller/wiki/Examples#specifying-some-global-and-relative-path) for a look on this ability.

**Note:** You can always use "../" like in any command line to go to the parent folder.

#### Ignore a file
To ignore some files that a pattern include, you can specifies the files you want to ignore in the library file, listing the `!` symbol and pass it a *string* or an *Array* with the files (or pattern) you want to ignore.

**Important**: To ignore files, you can either list the path of the ignored files or you can use a pattern like `**/file.ext`.

For example, see [Specifying files to ignore](https://github.com/ofrogon/cleanBowerInstaller/wiki/Examples#specifying-files-to-ignore) in the Examples section.

### Example
See the [example page](https://github.com/ofrogon/cleanBowerInstaller/wiki/Examples) for example of this section.