# Introduction

Sometimes it is important to display an indication that the requested resource was not found. To give you an example: If a user tries to access an invalid pattern which does not match any of the configured routes, the user is notified that something went wrong. You might also know this as a “404” or Not Found Page from traditional web pages.

## Example manifest.json configuration

To let our router know, that we have a fallback view we have to add the `bypassed` property to the router configuration. Here we simply tell our router which view we want to show in case a route is not matched/invalid. We do this by adding a target which we have defined within the `targets` section.

```json
"sap.ui5": {
    "routing": {
        "config": {
            "routerClass": "sap.m.routing.Router",
            "viewType": "XML",
            "viewPath": "someNamespace.projectName.view",
            "controlId": "app",
            "controlAggregation": "pages",
            "transition": "slide",
            "bypassed": {
				"target": "notFound"
			},
            "async": true
        },
        "routes": [{
            "name": "appHome",
            "pattern": "",
            "target": ["home"]
        }],
        "targets": {
            "home": {
                "viewType": "XML",
                "viewId": "home",
                "viewLevel": 1,
                "viewName": "Home"
            },
            "notFound": {
                "viewType": "XML",
                "viewId": "notFound",
                "viewName": "NotFound",
                "transition": "show"
            }
        }
    }
}
```

## Example XML View for Not Found pages
```XML
<mvc:View
    controllerName="someNamespace.projectName.controller.NotFound"
    xmlns="sap.m"
    xmlns:mvc="sap.ui.core.mvc">
    <MessagePage
        title="{i18n>NotFound}"
        text="{i18n>NotFound.text}"
        description="{i18n>NotFound.description}"/>
</mvc:View>
```

## How would this look?

If we now enter a URL that's invalid and therefore can't be matched to any route for example:
```url
http://<someHost>:<Port>/index.html#/somethingInvalidAfterTheHash
```
... we display the following view:

[[images/notFoundPageExample.png]]

## Conventions
* Always configure the bypassed property and a corresponding target
* Use the sap.m.MessagePage control to display routing related error messages