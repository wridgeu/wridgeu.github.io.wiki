# Basic Classes & Objects

In order to create a class you have to [extend](https://sapui5.hana.ondemand.com/#/api/sap.ui.base.Object/methods/sap.ui.base.Object.extend) the component/class ["__sap.ui.base.Object__"](https://sapui5.hana.ondemand.com/#/api/sap.ui.base.Object).
The extended class has a constructor comparable to other languages like ABAP or JAVA for example.

The constructor will be called when you create an object of your class.
```javascript
//create a new object of class myClass
const oNewObject = new myClass(someParameters);
```

The 'this'-keyword within the class refers to the object itself. Somewhat like 'me->' does in ABAP. 
But be careful, the 'this'-keyword means more than that in JS. 

A short but helpful explanation of what the 'this'-keyword is (or can be):
* ["The object that is executing the current function"](https://youtu.be/gvicrj31JOM?t=24)

In JS it isn't really possible to declare functions or attributes as private. To do so you adhere to common development 'standards/best practices'. By prefixing the function or attribute with an __underscore__ you declare it as private. There is no difference to this when developing in UI5.

```javascript
//declare a private method in my class
_someMethod : function(){
    //some code
}
```

## Example of a Class
The example shows a class named "Person". It extends the UI5 base object ["__sap.ui.base.Object__"](https://sapui5.hana.ondemand.com/#/api/sap.ui.base.Object). 

It has:
* constructor
* attributes (model; first-, last- and fullname)
* methods (functions: getFullName and getModel)
```javascript
sap.ui.define([
  "sap/ui/base/Object",
  "sap/ui/model/json/JSONModel"
], function(Object, JSONModel) {
  "use strict";
    return Object.extend("someNamespace.Folder.Person", {
        constructor: function(data) {
            if (data) {
                this.firstname = data.firstname;
                this.lastname  = data.lastname;
                this.fullname  = this.getFullName();
            }
            this.model = new JSONModel();
            this.model.setData(this);
        },
        getFullName: function() {
            return this.firstname + " " + this.lastname;
        },
        getModel: function() {
            return this.model;
        }
    });
});
```
Reminder what the [_.extend_](https://sapui5.hana.ondemand.com/#/api/sap.ui.base.Object/methods/sap.ui.base.Object.extend) actually takes in as arguments:
[[images/extend.png]]  

# Class Inheritance

To illustrate class inheritance I'll continue with the above example of the _Person_ class. This time however there will be a __parent__ class from which the class _Person_ inherits from.

## Parent Class
```javascript
sap.ui.define([
  "sap/ui/base/Object",
  "sap/ui/model/json/JSONModel"
], function(Object,JSONModel) {
  "use strict";
    return Object.extend("someNamespace.Folder.BaseObject", {
        constructor: function() {
            this.model = new JSONModel();
                this.model.setData(this);
        },
        getModel:function(){
            return this.model;
        }
    });
});
```

### [Example for inheritance on Plnkr(forked from Wouter)](http://next.plnkr.co/plunk/mBEk9uBfJxRvRUxGAc2I)
# Singleton Pattern

### Credits
All credits for the information above (and the code snippets) go to [Wouter Lemaire](https://people.sap.com/wouter.lemaire) and his fantastic blog series from 2015 as well as the UI5 documentation.

Blogs: 
* [Classes and Objects](https://blogs.sap.com/2015/12/28/ui5-classes-and-objects/)
* [Object Inheritance](https://blogs.sap.com/2015/12/28/ui5-classes-and-objects-inheritance/)
* [Singleton Pattern](https://blogs.sap.com/2015/12/29/ui5-classes-and-objects-singleton-pattern/)
* [Putting it all together](https://blogs.sap.com/2015/12/28/ui5-classes-and-objects-putting-it-all-together/)