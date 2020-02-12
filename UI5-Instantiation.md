
## Instantiating the App

Some might remember the classic way of instantiating a UI5 application within the index.html, like this:

```javascript
<script>
    sap.ui.getCore().attachInit(function () {
        sap.ui.require([
            "sap/ui/core/mvc/XMLView"
        ], function (XMLView) {
            XMLView.create({viewName: "nameSpace.testapp"}).then(function (oView) {
                oView.placeAt("content");
            });
        });
    });
</script>
```

Or in regards to the [UI5 Overview](https://github.com/SAPMarco/SAPMarco.github.io/wiki/UI5-Overview) (to show _Shell_ -> _ComponentContainer_):

```javascript
<script>
    sap.ui.getCore().attachInit(function () { 
        new sap.m.Shell({ 
            app: new sap.ui.core.ComponentContainer({ height: "100%", name: "testapp" }) 
            }).placeAt("content");
        });
</script>
```

It would be placed into the body of the your index.html file (via it's _id_) like so:

```html
<body class="sapUiBody" id="content"></body>
```

But where did that go? I just generated my application with it's basic scaffolding via the [Easy UI5 Generator](https://github.com/SAP/generator-easy-ui5) and I can't seem to find this instantiation. 

Thats where the Component.js file comes into play. The application was generated as a component. Imagine that each UI5 application, even standalone applications can be created as components themselves. In other words, websites that could be embedded by other websites or the SAP Fiori-Launchpad.

What you will find instead is something like this within your index.html:

```html
<!--For simplicity's sake I removed some attributes and tags from the UI5-Bootstrap and the HTML strcuture-->
<head>
    <script id="sap-ui-bootstrap"
		data-sap-ui-async="true"
        data-sap-ui-oninit="module:sap/ui/core/ComponentSupport">
    </script>
</head>
<body class="sapUiBody">
    <div data-sap-ui-component 
         data-name="namespace.testapp" 
         data-id="container" 
         data-settings='{"id" : "testapp"}'>
    </div>
</body>
```

What we see here is an (on startup of the application instantiated) component which was directly declared within the Div-Tag of our HTML (with custom attributes __'data-*'__). The bootstrap attribute ```data-sap-ui-oninit="module:sap/ui/core/ComponentSupport"``` is used to enable this feature called "[declarative component support](https://sapui5.hana.ondemand.com/#/topic/82a0fcecc3cb427c91469bc537ebdddf.html)".

Our div here is quite similiar to the ones in the respective [UI5 Documentation](https://sapui5.hana.ondemand.com/#/topic/82a0fcecc3cb427c91469bc537ebdddf.html):
```XML
<div data-sap-ui-component data-name="my.component"></div>
<div data-sap-ui-component data-name="my.component2"></div>
```

But where does the actual instantiation come from? By now we only know where and roughly why our website is placed into the body of our HTML.

Lets look into a simplified Component.js file:

```javascript
sap.ui.define([
	"sap/ui/core/UIComponent",
], function(UIComponent) {
	"use strict";

	return UIComponent.extend("namespace.testapp.Component", {
		metadata: {
			manifest: "json"
		},

		init: function() {
			// call the base component's init function
			UIComponent.prototype.init.apply(this, arguments);
			// enable routing
			this.getRouter().initialize();
		}
	});
});

```

As you can see here, within our Component.js we inherit from UIComponent and even call it's constructor at the very beginning (```init.apply(this, args)```). Now our application configuration file, the manifest.json, comes into play. As you can see at the very start of our own Component, we declared our component metadata to be our manifest and as the official [UI5 Documentation](https://sapui5.hana.ondemand.com/#/topic/b430345887f1419fba50320b57c1bdf9) already describes it:

"By default, the UI component creates the sap.ui5/rootView declared in the manifest as the root control."

Let's have a look into our manifest.json now:

```json
"sap.ui5": {
		"rootView": {
			"viewName": "namespace.testapp.view.Main",
			"type": "XML",
			"async": true,
			"id": "app"
		}
```

You could overwrite this behavior by implementing the  __createContent__ method within your own component or by overwriting the default behavior of the parents (UIComponent) createContent Method in the ```init``` method of your component.

Like so:

```javascript
init: function() {
    UIComponent.prototype.createContent = function(){
        return new sap.m.Label("someID", { text:"Overwriting parent behavior within init" });
    };

// or

createContent : function(){
    return new sap.m.Label("someID", { text:"Overwriting parent behavior with our behavior" });
}
```

Now, instead of seeing our empty base application with it's title and theming, we would just have a label displaying some text.