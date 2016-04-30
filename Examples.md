## Simple use
```
{
    "name": "simple-test",
    "dependencies": {
        "angular": "~1.2.0"
    },
    "cInstall": {
        "folder": {
            "js": "js/vendor/"
        },
        "source": {
            "angular": {
                "angular.js": "angular.js"
            }
        }
    }
}
```
### Result
```
js
└── vendor
   └── angular.js
```

-----
## With some option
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
### Result
```
public
├── js
|   └── vendor
|       └── bootstrap.js
├── css
|   └── bootstrap.css
└── fonts
    ├── glyphicons-halflings-regular.eot
    ├── glyphicons-halflings-regular.svg
    ├── glyphicons-halflings-regular.ttf
    └── glyphicons-halflings-regular.woff
```

-----
## Specifying some global and relative path
```
{
    "name": "simple-test",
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
                "bootstrap.min.js#min": "dist/js/bootstrap.min.js",
                "bootstrap.css": "dist/css/bootstrap.css",
                "bootstrap.min.css#/thisPathIsGlobal": "dist/css/bootstrap.min.css"
            }
        }
    }
}
```
### Result
```
public
├── js
|   └── vendor
|       ├── bootstrap.js
|       └── min
|           └── bootstrap.min.js
├── css
|   └── bootstrap.css
├── fonts
|   ├── glyphicons-halflings-regular.eot
|   ├── glyphicons-halflings-regular.svg
|   ├── glyphicons-halflings-regular.ttf
|   └── glyphicons-halflings-regular.woff
└── thisPathIsGlobal
    └── bootstrap.min.css
```
-----
## <a name="SFTI"></a>Specifying files to ignore
```
{
    "name": "simple-test",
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
                "!": ["dist/fonts/*.svg"],
                "glyphicons-halflings-regular.*": "dist/fonts/*",
                "bootstrap.js": "dist/js/bootstrap.js",
                "bootstrap.min.js#min": "dist/js/bootstrap.min.js",
                "bootstrap.css": "dist/css/bootstrap.css",
                "bootstrap.min.css#/thisPathIsGlobal": "dist/css/bootstrap.min.css"
            }
        }
    }
}
```
### Result
```
public
├── js
|   └── vendor
|       ├── bootstrap.js
|       └── min
|           └── bootstrap.min.js
├── css
|   └── bootstrap.css
├── fonts
|   ├── glyphicons-halflings-regular.eot
|   ├── glyphicons-halflings-regular.ttf
|   └── glyphicons-halflings-regular.woff
└── thisPathIsGlobal
    └── bootstrap.min.css
```

-----
## Real use case (from: [uCtrl website](https://github.com/uCtrl/Website))
```
{
    "name": "uCtrl-Website",
    "version": "0.0.1",
    "contributors": [
        "the name here <mail address here OPTIONAL>"
    ],
    "description": "Website and portal for the uCtrl web division",
    "keywords": [
        "uCtrl",
        "Automation"
    ],
    "license": "MIT",
    "homepage": "https://github.com/uCtrl/Website",
    "private": true,
    "dependencies": {
        "angular": "~1.2.23",
        "angular-bootstrap": "~0.11.0",
        "angular-translate": "~2.4.0",
        "bootstrap": "~3.2.0",
        "bootstrap-select": "~1.6.2",
        "fontawesome": "^4.2.0",
        "jquery": "~1.11.1",
        "jquery.scrollTo": "~1.4.13",
        "ui-router": "~0.2.11",
        "validator-js": "~3.18.0"
    },
    "cInstall": {
        "folder": {
            "js": "js/vendor/",
            "less": "css/less/",
            "otf, eot, svg, ttf, woff": "fonts/"
        },
        "option": {
            "default": {
                "folder": "public"
            }
        },
        "source": {
            "angular": {
                "angular.js": "angular.js"
            },
            "angular-bootstrap": {
                "ui-bootstrap.js": "ui-bootstrap.js",
                "ui-bootstrap-tpls.js": "ui-bootstrap-tpls.js"
            },
            "angular-translate": {
                "angular-translate.js": "angular-translate.js"
            },
            "bootstrap": {
                "glyphicons-halflings-regular.*": "dist/fonts/*",
                "bootstrap.js": "dist/js/bootstrap.js",
                "*.less#bootstrap": "less/*.less",
                "*.less#bootstrap/mixins": "less/mixins/*.less"
            },
            "bootstrap-select": {
                "bootstrap-select.less#bootstrapSelect": "less/bootstrap-select.less",
                "bootstrap-select.js": "dist/js/bootstrap-select.js"
            },
            "fontawesome": {
                "FontAwesome.otf": "fonts/FontAwesome.otf",
                "fontawesome-webfont.*": "fonts/fontawesome-webfont.*",
                "*.less#fontawesome": "less/*.less"
            },
            "jquery": {
                "jquery.js": "dist/jquery.js"
            },
            "jquery.scrollTo": {
                "jquery.scrollTo.js": "jquery.scrollTo.js"
            },
            "ui-router": {
                "angular-ui-router.js": "release/angular-ui-router.js"
            },
            "validator-js": {
                "validator.js": "validator.js"
            }
        }
    }
}
```
### Result (folder hierarchy only)
```
public
├── js
|   └── vendor
|       └── [files]
├── css
|   └── less
|       ├── bootstrap
|       |   ├── mixins
|       |   |   └── [files]
|       |   └── [files]
|       ├── bootStrapSelect
|       |   └── [files]
|       └── fontawesome
|           └── [files]
└── fonts
    └── [files]
```