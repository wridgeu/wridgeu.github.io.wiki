# Basic Classes & Objects

In order to create a class you have to [.extend](https://sapui5.hana.ondemand.com/#/api/sap.ui.base.Object/methods/sap.ui.base.Object.extend) the component/class ["__sap.ui.base.Object__"](https://sapui5.hana.ondemand.com/#/api/sap.ui.base.Object).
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

It consists of:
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
Reminder what the [_.extend_](https://sapui5.hana.ondemand.com/#/api/sap.ui.base.Object/methods/sap.ui.base.Object.extend) method actually takes in as arguments:
* __sClassName__ - _string_ - name of the class to be created
* __oClassInfo?__ - _object_ - structured object with information about the class
* __FNMetaImpl?__ - _function_ - constructor function for the metadata object. If not given, it defaults to sap.ui.base.Metadata.

[[images/extend.png]]  

# Class Inheritance

To illustrate class inheritance I'll continue with the above example of the _Person_ class. This time however there will be a __Parent__ class from which the "_Person_" class inherits from.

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
        getModel: function(){
            return this.model;
        }
    });
});
```
In order to use the above mentioned class as __Parent__ class for other classes we will have to extend __this (BaseObject)__ class instead of ["__sap.ui.base.Object__"](https://sapui5.hana.ondemand.com/#/api/sap.ui.base.Object). Besides extending the Parent class we'll also have to _call the constructor_ of the __Parent__ class within the __child__ class.

We do this like so:
```javascript
    nameOfParentClass.call(this);
```
## Child Class
```javascript
sap.ui.define([
    "someNamespace/Folder/BaseObject"
], function(BaseObject) {
  "use strict";
    return BaseObject.extend("someNamespace.Folder.Person", {
        constructor: function(data) {
            BaseObject.call(this);
            if(data){
                this.firstname = data.firstname;
                this.lastname  = data.lastname;
                this.fullname  = this.getFullName();
            }
        },
        getFullName: function(){
            return this.firstname+" "+this.lastname;
        }
    });
});
```
There is no need to have the creation and retrieval of the model within the constructor of the _Person_ class. This is now done within the Parent of _Person_. When creating an object of the _Person_ class, it will also have the functions of the Parent class.

## Code in View-Controller
```javascript
onInit:function(){
     this.p = new Person({firstname:"Wouter",lastname:"Lemaire"});
     this.getView().setModel(this.p.getModel(),"person");
}
```

All the properties of the object can be used within the view. It is possible to bind the above mentioned model "person" to the XML-View.

## XML-View Example
```xml
<Input value="{person>/firstname}" editable="false"></Input>
<Input value="{person>/lastname}"  editable="false"></Input>
<Input value="{person>/fullname}"  editable="false"></Input>
```

### [Example project for inheritance on Plnkr (forked from Wouter)](http://next.plnkr.co/plunk/mBEk9uBfJxRvRUxGAc2I)

# Full Example

There will be multiple values from two input fields that will be stored within a table. Theres the object "Person" which has one or more "Skills". In the example you can add different Skills to a Person.

The inheritance will look like this:

* BaseClass<-Person
* BaseClass<-Skill
* View-Controller [.extend](https://sapui5.hana.ondemand.com/#/api/sap.ui.base.Object/methods/sap.ui.base.Object.extend) ["__sap.ui.core.mvc.Controller__"](https://sapui5.hana.ondemand.com/#/api/sap.ui.core.mvc.Controller) and uses the Classes Person and Skill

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
## Child Class - Person

The _Person_ class will inherit from the _Parent_ class. It will also have a function to add skills to the _Person_ object. After adding a skill, it will have to update the model with the [refresh function](https://sapui5.hana.ondemand.com/#/api/sap.ui.model.Model%23methods/refresh). 

The [_refresh_]((https://sapui5.hana.ondemand.com/#/api/sap.ui.model.Model%23methods/refresh)) function itself comes from "__sap.ui.model.Model__" which is an abstract base class for model objects. Description for the method: "This will check all bindings for updated data and update the controls if data has been changed." 
This could probably be replaced with the 'observe'-property of JSONModels, which is currently still marked as experimental.

```javascript
sap.ui.define([
    "someNamespace/Folder/BaseObject"
], function(BaseObject) {
  "use strict";
    return BaseObject.extend("someNamespace.Folder.Person", {
        constructor: function(data) {
            BaseObject.call(this);
            if(data){
                this.firstname = data.firstname;
                this.lastname = data.lastname;
                this.fullname = this.getFullName();
            }
            this.skills = [];
        },
        getFullName:function(){
            return this.firstname+" "+this.lastname;
        },
        addSkill:function(skill){
            this.skills.push(skill);
            this.model.refresh();
        }
    });
});
```

The Skill class holds the _name_ and _value_ attributes and inherits from the Parent class.

## Child Class - Skill
```javascript
sap.ui.define([
    "someNamespace/Folder/BaseObject"
], function(BaseObject) {
  "use strict";
  return BaseObject.extend("someNamespace.Folder.Skill", {
      constructor: function(data) {
        BaseObject.call(this);
        if(data){
            this.name = data.name;
            this.value = data.value;
        }
      }
    });
});
```

The model can now be used within the view. Therefore you have to bind it in the respective view-controller. 

## Code in View-Controller
```javascript
sap.ui.define([
    "sap/ui/core/mvc/Controller",
    "sap/ui/model/json/JSONModel",
    "someNamespace/Folder/Person",
    "someNamespace/Folder/Skill"
], function (Controller, JSONModel, Person, Skill) {
    "use strict";

    return Controller.extend("someNamespace.views.main", {
      
        onInit:function(){ 	
            //bind person object this.p to view as model "person"
            this.p = new Person({firstname:"Wouter",lastname:"Lemaire"});
            this.getView().setModel(this.p.getModel(),"person");
            //bind skill object this.s to view as model "skill"
            this.s = new Skill({name:"name",value:"value"});
            this.getView().setModel(this.s.getModel(),"skill");
        },
        addSkill: function() {
            //add skill (pushes new skill object to skill-array and refresh the model)
            this.p.addSkill(this.s);
            //create new empty skill object and bind it 
            this.s = new Skill({name:"name",value:"value"});
            this.getView().setModel(this.s.getModel(),"skill");
        }
    });
});
```

### [Example project for the 'FULL' example on Plnkr (forked from Wouter)](http://next.plnkr.co/plunk/2F14DX7zA3tqnPrh)


# Singleton Pattern

To implement a singleton in UI5 you have to create a basic class. Instead of returning this class, you have to return a function that creates an instance of your Singleton class. This function will only make a new object/instance of the class the first time (if no instance/object exists). To know if an instance/object is already created, you can use a global variable to keep the active object/instance.

```javascript
sap.ui.define([
  "sap/ui/base/Object",
  "someNamespace/Folder/Person",
  "someNamespace/Folder/Skill"
], function(Object,Person,Skill) {
  "use strict";
    var instance;
    var services = Object.extend("someNamespace.Folder.services", {
        constructor:function(){
            this.person = {};
            this.skill = {};
        },
        setPerson:function(firstname,lastname){
            this.person = new Person({firstname:firstname, lastname:lastname});
        },
        newSkill:function(skill){
            this.person.addSkill(skill);
        },
        getInitialSkill:function(){
            this.skill = new Skill({name:"name",value:"value"});
            return this.skill;
        }
    });
    return {
            getInstance: function () {
                if (!instance) {
                    instance = new services();
                }
                return instance;
            }
    };
});
```

Usage of the singleton within the UI5 project:

```javascript
services.getInstance();
```

The function _setPerson_ will create an object of the Person class. We can access all properties of the singleton instance as follows:

```javascript
services.getInstance().person
```

The function _newSkill_ will add a skill to the Person object and the function _getInitialSkill_ will create an empty Skill object.

### Credits
All credits for the information above (and the code snippets) go to [Wouter Lemaire](https://people.sap.com/wouter.lemaire) and his fantastic blog series from 2015 as well as the UI5 documentation. 

Blogs Series: 
* [Classes and Objects](https://blogs.sap.com/2015/12/28/ui5-classes-and-objects/)
* [Object Inheritance](https://blogs.sap.com/2015/12/28/ui5-classes-and-objects-inheritance/)
* [Singleton Pattern](https://blogs.sap.com/2015/12/29/ui5-classes-and-objects-singleton-pattern/)
* [Putting it all together](https://blogs.sap.com/2015/12/28/ui5-classes-and-objects-putting-it-all-together/)

PS: I haven't changed the parameters (e.g. name/lastname) within most of the code snippets on purpose. So you can tell that the code is not my own.
