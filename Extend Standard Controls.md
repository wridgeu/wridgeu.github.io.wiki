# Introduction

"The base class for all controls in SAPUI5 is __"sap.ui.core.Control"__. To inherit and extend the functionality, specific controls can either inherit from the base class, or from another control." - UI5 Documentation on '[Working with Controls](https://sapui5.hana.ondemand.com/#/topic/91f0a22d6f4d1014b6dd926db0e91070.html)'

After having learned how [classes and objects](https://github.com/SAPMarco/SAPMarco.github.io/wiki/UI5-Classes-and-Objects) are handled in UI5, learning how to [.extend](https://sapui5.hana.ondemand.com/#/api/sap.ui.base.Object/methods/sap.ui.base.Object.extend) an already existing control will be easier. After all, UI5 controls are just classes themselves. 

Let's take the __"sap.m.Input"__ control as an example and have a quick look into it's [Documentation](https://sapui5.hana.ondemand.com/#/api/sap.m.Input). 

See how the Input control is defined as _class_:

[[images/sapmInputDocumentationDefinition.png]]

# What are Controls made of?

Controls [consist](https://sapui5.hana.ondemand.com/#/topic/91f0a22d6f4d1014b6dd926db0e91070.html) of:

* Control name
  * library name (optional) + control name 
* Control metadata
  * properties
    * automatic generated getter/setter methods
  * events
    * automatic generated attach, detach and fire methods
  * aggregations
  * associations
* Methods
* Renderer
  * also a method (but a "special" one)  

More information about the metadata of a control [here ...](https://sapui5.hana.ondemand.com/#/topic/7b52540d9d8c4e00b9723151622bbb64)

## Control Extension Scaffold

```javascript
sap.ui.define([
	"sap/m/Input"
], function(Input) {
	"use strict";

	return Input.extend("some.Namespace.Folder.ControlExtName", {

		metadata: {
			properties: {
				//some properties
			},
			aggregations: {
				//some aggregations (e.g. Item)
			},
			associations: {
				//some associations (e.g. Label -> Field)
			},
			events: {
				//some event (e.g. onSomething)
			}
		},
		//In the init function that is called by SAPUI5 automatically,
		//whenever a new instance of the control is instantiated
		init: function() {
			//call constructor of parent
			Input.prototype.init.call(this);
			// add our own 'reaction' when the 
			// already existing ValueHelpRequest event gets fired
			this.attachValueHelpRequest(this.onValueHelpRequest);
		},
		//implement our reaction
		onValueHelpRequest: function(oEvent) {
			//maybe fire our own event onSomething		
		},
		
		//onBeforeRendering: function(){}, 
		
		//onAfterRendering: function(){}, 
		
		//exit: function(){} ...
		
		// declare the use of the standard renderer 
		// from the parent control
		renderer: "sap.m.InputRenderer" 
	});
});
```

### Firing an Event

Maybe you want to react on standard [browser events](https://help.sap.com/doc/erp_hcm_ias2_2014_01/2.0INITIALSHIPMENT/en-US/91/f1b3856f4d1014b6dd926db0e91070/content.htm?no_cache=true). In the following example we react on the pseudo standard "sapenter". Then we fire our custom event which had to be declared in the event section of the metadata in our (extending) class. 

```javascript
// react on standard event 'Enter' and add functionality
Input.prototype.onsapenter = function(oEvent) {

	this.fireCustomEvent({parameterOfEvent: oEvent});
	
}
```

### Setting an Aggregation

In the following example we technically inherit from __"sap/ui/core/Control"__, which in this case is just used as example. You'd use this inheritance usually when creating complete custom controls as it is the base class for every control.

```javascript
sap.ui.define([
		"sap/ui/core/Control",
		"sap/m/Button"
	], function(someControl, Button){
	return someControl.extend("some.Namespace.Folder.Name", {
		metadata: {
			properties: {
				//some properties
			},
			aggregations: {
				button: {
					type: "sap.m.Button",
					multiple: false,
					visibility: "hidden" 
				}
			},
			associations: {
				//some associations
			},
			events: {
				press: {}
			}
		},

		init: function(){
			//save our context to 'that'
			var that = this;
			//create new button control
			this.oButton = new Button({
				press: function(oEvt){
					that.firePress(oEvt);
				}
			});
			//set instantiated aggregation
			that.setAggregation("button", this.oButton);
		},

		renderer: function(oRm, oCustomControl){
			//since we just inherit from Control there is no parent renderer
			//render our aggregation:
			oRm.renderControl(oCustomControl.getAggregation("button"));
		}
	})
});
```

### Alternative way of declaring Renderer

Instead of just calling the renderer of our parent, we can add onto it with our own custom HTML.

The oRM is the "SAPUI5 Render Manager" that can be used to write strings and control properties to the HTML page.

```javascript
renderer: function(oRM, oInput) {
	//render standard control
	sap.m.InputRenderer.render(oRM, oInput);
	//add more custom html with oRm ...
}
```

More information specifically about the UI5 Render Manager [here ...](https://github.com/SAPMarco/SAPMarco.github.io/wiki/UI5-Render-Manager)

## Using the extended control in our XML View

In order to use a custom control you have to declare an XML-Namespace.

```XML
<!-- create namespace -->
<mvc:View [...]
	xmlns:myNamespace="some.Namespace.ProjectName.FolderWithControls">
```

After having declared your XML-Namespace, you're free to use your control within the XML-View.

```XML
<!-- usage of namespace/control in View -->
<content>
	<myNamespace:NameOfControl/>
</content>
```

# Full Example of an Extension

The example was mainly taken from a very helpful SAP Community [blog post here](https://blogs.sap.com/2020/02/13/how-to-extend-a-standard-sapui5-control/). His github example app can be found [here](https://github.com/Sagi44/ExtendedSAPUI5Control).