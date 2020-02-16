
## About the UI5 Render Manager

More information about the UI5 render manager can be found [here ...](
https://sapui5.hana.ondemand.com/#/api/sap.ui.core.RenderManager)

... or within the [documentation](https://sapui5.hana.ondemand.com/#/topic/91f393916f4d1014b6dd926db0e91070).

### The old way

```javascript
renderer: function(oRM, oCustomControl){
    oRM.write("<div");
    oRM.writeControlData(oCustomControl);
    oRM.addClass("someCSSClass");
    oRM.writeClasses();
    oRM.write(">");
    oRM.renderControl(oCustomControl.getAggregation("_label", oCustomControl));
    oRM.write("</div>");
}
```

__Rendered in HTML__

[[images/CustomControl_oRM_Alt.png]]

### The new way

```javascript
renderer: function(oRM, oCustomControl){
    oRM.openStart("div", oCustomControl);
    oRM.class("someCSSClassHere");
    oRM.openEnd();
    oRM.renderControl(oCustomControl.getAggregation("_label", CustomControl)); 
    oRM.close("div");
}
``` 

__Rendered in HTML__

[[images/CustomControl_oRM_Neu.png]]

Rendered with small adjustment to _.openStart_ method, following a hint in the UI5 Documentation about optimization of the renderer. Here, instead of giving the entire element as second parameter we just hand over the Id where we can add our own suffix.

```javascript
oRM.openStart("div", oCustomControl.getId()+"-suffix")
```

__Rendered in HTML__

[[images/CustomControl_oRM_Neu_efficient_DOM_Update.png]]