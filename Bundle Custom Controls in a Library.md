# Introduction

## Basic File Structure

This diagram depicts the complete folder structure of a library named "some.lib" containing one control named "SomeControl" (so the full control name is "some.lib.SomeControl") - [from Docs](https://github.com/SAP/openui5/blob/master/docs/controllibraries.md).

```text
some.lib/
+---src/
|   +---some/
|       +---lib/
|           +---themes/
|               +---base/
|                   +---img/
|                       img-RTL/
|                       library.source.less
|                       SomeControl.less
|                   sap_bluecrystal/
|                   +---img/
|                       img-RTL/
|                       library.source.less
|                       SomeControl.less
|           .library
|           library.js
|           messagebundle.properties
|           messagebundle_<any-locale>.properties
|           SomeControl.js
|           SomeControlRenderer.js
+---test/
    +---some/
        +---lib/
            +---SomeControl.html
                qunit/
                +---testsuite.qunit.html
                    SomeControl.qunit.html
                visual/
                +---visual.suite.js
                    SomeControl.spec.js
```

## Basic Steps for Consumption

1. Build & Deploy to application
2. Add new library as dependency of the consumer application
3. (Adjust resourceroots of consuming application to where the library sits)
4. Use custom control in the application:
    * Add XML namespace
    * Use XML namespace+control

## A Few Steps in [Pictures](https://www.slideshare.net/ThomasNelissen/develop-custom-sapui5-libraries-using-sap-web-ide)

Credits to [Flexso Digital](https://www.slideshare.net/ThomasNelissen/develop-custom-sapui5-libraries-using-sap-web-ide).

### Get Started
[[images/createlib1.png]]

### File Structure
[[images/createlib2.png]]

### Library.js File
[[images/createlib3.png]]

### Manifest.json File
[[images/createlib4.png]]

### Consume a Library
[[images/createlib5.png]]

## More Information
There is a lot of information about creating those libraries. Sadly none of them is really "up-to-date" therefore you kind of have to work your way through everything and figure out what works best for you. Since I do not cover a custom library in my _playground_ application, I'll list a few examples together with some info-material:

* [Grunt-Tasks for UI5, Important Task: 'Preload'](https://github.com/SAP/grunt-openui5)
* [Developing Content for UI5 - control-libraries](https://github.com/SAP/openui5/blob/master/docs/controllibraries.md)
* [Create UI5 Lib. for Ui5Lab](https://blogs.sap.com/2018/03/02/create-your-own-ui5-library-for-ui5lab/)
* [Creating a reusable library in UI5 - with WebIDE](https://blogs.sap.com/2018/02/20/creating-a-reusable-library-in-sap-ui5/)
* [Example Library for Flatpickr](https://github.com/StErMi/openui5-flatpickr)
* [UI5Con BE, 2020](https://www.slideshare.net/ThomasNelissen/develop-custom-sapui5-libraries-using-sap-web-ide)