# Table of Contents
1. [Manifest description](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#manifest-description)
   1. [Version](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#version)
   1. [Properties](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#properties)
      1. [Basic property](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#basic-property)
      1. [Id property](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#id-property)
      1. [Foreign property](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#foreign-property)
      1. [Array property](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#array-property)
   1. [Restrictions](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#restrictions)
      1. [Enumeration](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#enumeration)
      1. [Interval](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#interval)
      1. [Pattern](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#pattern)
      1. [Length](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#length)
      1. [Size](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#size)
      1. [Not null](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#not-null)
      1. [Not empty](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#not-empty)
      1. [Required](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#required)
      1. [Model name](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#model-name)
   1. [Local property type](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#local-property-type)
   1. [Inheritance](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#inheritance)
   1. [Share id](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#share-id)
   1. [Associate a class object](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#associate-a-class-object)
   1. [Main](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#main)
   1. [Serializable](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#serializable)
1. [Namespace](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#namespace)
1. [Autoloading](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#autoloading)
1. [Manifest Person example](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest#manifest-person-example)

# Manifest description
A Manifest permit to describe a concept by listing its properties. Manifests can be defined in XML or JSON format. for each example we will illustrate XML and JSON format.  
To explain what is a Manifest we will build a manifest that describe a `person` as example. In this chapter we will omit namespaces and autoloading to simplify explanations.

## Version
You have to specify the manifest version to determine which parser will be used to parse the document. There is currently two allowed version `2.0` and `3.0`. Only version `3.0` is documented. 
```XML
<manifest version="3.0">
    <properties>
        ...
    </properties>
</manifest>
```
```JSON
{
    "version": "3.0",
    "properties": []
}
```
## Properties
### Basic property
A property has a name and a type. The type is Either a name of another complex model that you have defined (for example `House`, `Company` or `Film`...), or a pre-defined simple type : 
* boolean
* integer
* index
* float
* string
* dateTime
* percentage
```XML
<manifest>
    <properties>
        <property name="firstName" type="string"/>
        <property name="home" type="House"/>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "firstName",
            "type": "string"
        }
        {
            "name": "home",
            "type": "House"
        }
    ]
}
```
### Id property
We want an id to find easily a person, so we need to add an id property.  
An id property is a part of a model id. Commonly models have only  one id property but you can define several id properties.  
To define a property as id property, you just have to add an attribute `is_id` (id must be a float, integer or string).  
```XML
<manifest>
    <properties>
        <property name="id" type="string" is_id="1"/>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "id",
            "type": "string",
            "is_id": true
        }
    ]
}
```
### Foreign property
A Foreign property is a property that contain the key `is_foreign`, it refers another Object that has an existence elsewhere. Like described before `Person` may have a property `home`, and this property is basically a foreign property because a house may exist without it's owner.  
Often a foreign value is serialized in a different place, for example if we store `Person` and `House` in SQL database, they would be in different tables and `Person` table would only refer to a `House` id.
```XML
<manifest>
    <properties>
        <property name="home" type="House" is_foreign="1"/>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "home",
            "type": "House",
            "is_foreign": true
        }
    ]
}
```

### Array property
We want to have a property `middleNames`. actually a person can have a second name, third name...
so we can define an array property to store these names.
```XML
<manifest>
    <properties>
        <property name="middleNames" type="array">
            <values name="middleName" type="string"/>
        </property>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "middleNames",
            "type": "array",
            "values": {
                "name": "middleName",
                "type": "string"
            }
        }
    ]
}
```
As you can see in node values, the name of each element must be specified (basically it's the singular of property name)

Now we want to have a property `children`, and a child is a person that can exist elsewhere so we can build a foreign property array.
```XML
<manifest>
    <properties>
        <property name="children" type="array" is_foreign="1">
            <values name="child" type="Person"/>
        </property>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "children",
            "type": "array",
            "values": {
                "name": "child",
                "type": "Person"
            },
            "is_foreign": true
        }
    ]
}
```
By default, an array property describes an indexed array, but you can define an associative array by adding `is_associative` attribute.
```XML
<manifest>
    <properties>
        <property name="middleNames" type="array" is_associative="1">
            <values name="middleName" type="string"/>
        </property>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "middleNames",
            "type": "array",
            "is_associative": true,
            "values": {
                "name": "middleName",
                "type": "string"
            }
        }
    ]
}
```
## Restrictions
Some restrictions may be applied on properties. A restriction is a rule that a property value must satisfy. 
A property may have several restrictions.
### Enumeration
We want to have a property `sex` and this property can have only 2 values : male or female. So we must define an enumeration.
```XML
<manifest>
    <properties>
        <property name="sex" type="string">
            <enum>
                <value>male</value>
                <value>female</value>
            </enum>
        </property>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "sex",
            "type": "string",
            "enum": [
                "male",
                "female"
            ]
        }
    ]
}
```
Enumerations are allowed on `integer`, `float` and `string`
### Interval
We want to have a property `age` so type might be `integer` but there is only a reasonable range of possible values. Actually a person can't be 300 years old or -20 (negative). So we must add an interval of allowed values.  
To define an interval, we use mathematic notation : 
 * `[a,b]` means `a <= value <= b`
 * `]a,b[` means `a < value < b`
 * `[a,b[` means `a <= value < b`
 * `]a,b]` means `a < value <= b`
 * `]a,]`  means `value > a`
 * `[,a]`  means `value <= a`
```XML
<manifest>
    <properties>
        <property name="age" type="integer" interval="[0,130]"/>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "age",
            "type": "integer",
            "interval": "[0,130]"
        }
    ]
}
```
Intervals are allowed on `integer`, `float` and `ComhonDateTime`
### Pattern
Earlier we have defined properties `firstName` and `middleNames` with type string. But a name can only contain alphabetic characters and possibly a `-` (we suppose we use only latin script), so to restrict range of values we can define a `pattern` that will refer to a regular expression.
```XML
<manifest>
    <properties>
        <property name="firstName" type="string" pattern="name"/>
        <property name="middleNames" type="array">
            <values name="middleName" pattern="name" type="string"/>
        </property>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "firstName",
            "type": "string",
            "pattern": "name"
        },
        {
            "name": "middleNames",
            "type": "array",
            "values": {
                "name": "middleName",
                "type": "string",
                "pattern": "name"
            }
        }
    ]
}
```
At this point we have specified the pattern but we don't have defined the regular expression.  
All regular expressions that you want to define must be regrouped in a unique json file.
So regular expressions file content should at least look like this : 
```JSON
{
    "name": "/^[a-zA-Z0-9_-]*$/"
}
```
The regular expression must be compatible for function [preg_match](http://php.net/manual/en/function.preg-match.php).

You can register your regex file where you want on your system, you just have to reference it in `config` file (already seen in [Configuration](https://github.com/comhon-project/comhon/wiki/Configuration) page).  

### Length
We can define a range for string length by adding restriction `length` on property. Length follow same syntaxe than `interval`. If you want an exact `length`, it may look like `[x,x]`
```XML
<manifest>
    <properties>
        <property name="name" type="string" length="[2,20]"/>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "name",
            "type": "string",
            "length": "[2,20]"
        }
    ]
}
```
### Size
We can define a range for array size by adding restriction `size` on array property. Size follow same syntaxe than `interval`. If you want an exact `size`, it may look like `[x,x]`
```XML
<manifest>
    <properties>
        <property name="middleNames" type="array" size="[0,3]">
            <values name="middleName" type="string" length="[2,20]"/>
        </property>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "middleNames",
            "type": "array",
            "values": {
                "name": "middleName",
                "type": "string",
                "length": "[2,20]"
            },
            "size": "[0,3]"
        }
    ]
}
```
### Not null
We can define a property as not null by adding restriction `not_null` on property to prevent to set a null value.  
```XML
<manifest>
    <properties>
        <property name="firstName" type="string" not_null="1"/>
        <property name="middleNames" type="array" not_null="1">
            <values name="middleName" type="string" not_null="1"/>
        </property>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "firstName",
            "type": "string",
            "not_null": true
        },
        {
            "name": "middleNames",
            "type": "array",
            "values": {
                "name": "middleName",
                "type": "string",
                "not_null": true
            },
            "not_null": true
        }
    ]
}
```
### Not empty
We can define a property as not empty by adding restriction `not_empty` on :  
* string property to prevent to set an empty string (`''`).  
* array property to prevent to set an empty array (`[]`).  
```XML
<manifest>
    <properties>
        <property name="firstName" type="string" not_empty="1"/>
        <property name="middleNames" type="array" not_empty="1">
            <values name="middleName" type="string" not_empty="1"/>
        </property>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "firstName",
            "type": "string",
            "not_empty": true
        },
        {
            "name": "middleNames",
            "type": "array",
            "values": {
                "name": "middleName",
                "type": "string",
                "not_empty": true
            },
            "not_empty": true
        }
    ]
}
```
### Required
We can define a property as required by adding restriction `is_required`. A required value has to be set.
Even if a property is required, it can be set as null, so if you want a required not null value, you have to define `is_required` AND `not_null` restrictions. 
```XML
<manifest>
    <properties>
        <property name="firstName" type="string" is_required="1"/>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "firstName",
            "type": "string",
            "is_required": true
        }
    ]
}
```
### Model name
We can define restriction `is_model_name`. This restriction may be defined if property value is a model name. model existence will be checked automatically.
```XML
<manifest>
    <properties>
        <property name="my_value" type="string" is_model_name="1"/>
    </properties>
</manifest>
```
```JSON
{
    "properties": [
        {
            "name": "my_value",
            "type": "string",
            "is_model_name": true
        }
    ]
}
```

## Local property type
We want to add a property `tattoos`. A tattoo is not a simple thing, we must define a model to define it. But where define this model ? In Another Manifest file ? no because a tattoo exists only on `Person` body (on domestic animal too but to simply we ignore it). So we define a `local property type` inside `Person` manifest. By the way we could define another manifest file, but it's more efficient and more understandable to define a `local property type` in this case.

A local type follow exactly the same structure as a manifest except that it can't contain its local types
```XML
<manifest>
    <types>
        <type name="Tattoo">
            <properties>
                <property name="type" type="string"/>
                <property name="location" type="string"/>
                <property name="tattooArtist" type="Person" is_foreign="1"/>
            </properties>
	</type>
        <!-- a local property type can contain another one -->
        <type name="Example">
            <properties>
                <property name="tattoo" type="Tattoo" />
                <property name="a_name" type="string"/>
            </properties>
        </type>
    </types>

    <properties>
        <property name="tattoos" type="array">
            <values name="tattoo" type="Tattoo"/>
        </property>
        <property name="example" type="Example"/>
    </properties>
</manifest>
```
```JSON
{
    "types": [
        {
            "name": "Tattoo",
            "properties": [
                {
                    "name": "type",
                    "type": "string"
                },
                {
                    "name": "location",
                    "type": "string"
                },
                {
                    "name": "tattooArtist",
                    "type": "Person",
                    "is_foreign": true
                }
            ]
        }
    ],
    "properties": [
        {
            "name": "tattoos",
            "type": "array",
            "values": {
                "name": "tattoo",
                "type": "Tattoo"
            }
        }
    ]
}
```
As you can see in `xml` example, a local type can contain other local types.  

Use local types if they are not too complex and if they are (almost) always used. Otherwise It's preferable to define other manifests that are loaded only if needed and it avoid to have too complex manifest.

## Inheritance
A model can extends another one. Multiple inheritance is managed so model may extends several models. All properties of parent model(s) are added to inherited model. Inherited model can't redefine an existing property in parent model. Inheritance can be defined on manifests and on local types.

Before we have defined a property `sex` with an enumeration, but another way to do is to define two new manifests `Man` and `Woman` that extends `Person`.  

`Woman` manifest may look like :
```XML
<manifest>
    <extends>
        <type>Person</type>
    </extends>
    <properties>
        <property name="pregnant" type="boolean">
    </properties>
</manifest>
```
```JSON
{
    "extends": ["Person"],
    "properties": [
        {
            "name": "pregnant",
            "type": "boolean"
        }
    ]
}
```
Before we have defined a property `tattoos` but we can add a property `piercings` for example, and those two property are very similar so we can inherit models `tattoo` and `piercing` from `bodyArt`.
```XML
<manifest>
    <types>
        <type name="BodyArt">
            <properties>
                <property name="type" type="string"/>
                <property name="location" type="string"/>
            </properties>
        </type>
        <type name="Tattoo">
            <extends>
                <type>BodyArt</type>
            </extends>
            <properties>
                <property name="tattooArtist" type="Person" is_foreign="1"/>
            </properties>
        </type>
        <type name="Piercing">
            <extends>
                <type>BodyArt</type>
            </extends>
            <properties>
                <property name="piercer" type="Person" is_foreign="1"/>
            </properties>
        </type>
    </types>
    <properties/>
</manifest>
```
```JSON
{
        "types": [
        {
            "name": "BodyArt",
            "properties": [
                {
                    "name": "type",
                    "type": "string"
                },
                {
                    "name": "location",
                    "type": "string"
                }
            ]
        },
        {
            "name": "Tattoo",
            "extends": ["BodyArt"],
            "properties": [
                {
                    "name": "tattooArtist",
                    "type": "Person",
                    "is_foreign": true
                }
            ]
        },
        {
            "name": "Piercing",
            "extends": ["BodyArt"],
            "properties": [
                {
                    "name": "piercer",
                    "type": "Person",
                    "is_foreign": true
                }
            ]
        }
    ],
    "properties": []
}
```
for multiple inheritance we just have to indicate several model names.
```XML
<manifest>
    <extends>
        <type>FirstParent</type>
        <type>SecondParent</type>
    </extends>
    <properties/>
</manifest>
```
```JSON
{
    "extends": ["FirstParent","SecondParent"],
    "properties": []
}
```
## Share id
Here we will just define how to set a share id. For more informations about what is share id, take a look at [Share id](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Object-management#share-id) chapter.

There are two way to define a share id :
* With `share_parent_id` attribute. If model inherit from another one, it will share id with parent model. If a model inherit from several models (multiple inheritance), it will share id with the first parent model. Models may have same share id in cascade.

For example following manifest example will share it id with `FirstParent` model
```XML
<manifest share_parent_id="1">
    <extends>
        <type>FirstParent</type>
        <type>SecondParent</type>
    </extends>
    <properties/>
</manifest>
```
```JSON
{
    "share_parent_id": true,
    "extends": ["FirstParent","SecondParent"],
    "properties": []
}
```
* With `shared_id` attribute. You can define directly the model that will share id with current defined model. You can't specify any model, current model must inherit from specified model.
```XML
<manifest shared_id="GrandParent">
    <extends>
        <type>Parent</type>
    </extends>
    <properties/>
</manifest>
```
```JSON
{
    "shared_id": "GrandParent",
    "extends": ["Parent"],
    "properties": []
}
```
## Associate a class object
if you want to associate a class to your manifest you can define it in the attribute `object`. The class must contain namespace.
```XML
<manifest object="\Fully\Qualified\Name\Class">
    <properties/>
</manifest>
```
```JSON
{
    "object": "\\Fully\\Qualified\\Name\\Class",
    "properties": []
}
```
Take a look at [Getting started](https://github.com/comhon-project/comhon/wiki/Getting-started#extends-from-object) page to know how to define a class object and how to instanciate it.

## Main
The `is_main` attribute permit to identify model as `main model`. Objects with main model may be stored in [Main Object Collection](https://github.com/comhon-project/comhon/wiki/Object-management#main-object-collection).
```XML
<manifest is_main="1">
    <properties/>
</manifest>
```
```JSON
{
    "is_main": true,
    "properties": []
}
```
## Serializable
The `is_serializable` attribute permit to identify model as `serializable model`. Objects with serializable model may be serialized/deserialized (in sqlTable, JSON file, XML file...). A serializable model is automatically considered as main model.
```XML
<manifest is_serializable="1">
    <properties/>
</manifest>
```
```JSON
{
    "is_serializable": true,
    "properties": []
}
```
# Namespace
All models described with manifests and local types have an associated namespace. All namespace are prefixed by a name that correspond to a specific autoloading (we will see why in next chapter). For example all [Comhon!]() models are prefixed by `Comhon\`. Here are some examples :
* the Fully qualified name of model `Config` is `Comhon\Config`
* the Fully qualified name of model `SqlDatabase` is `Comhon\SqlDatabase` 

In a manifest you can refer to a model by using fully qualified name of a model or use name relative to current manifest namespace. A fully qualified name begin with a `\` and relative name don't. Simple models doesn't have backslash and are not concerned by namespace (see list of [simple models](https://github.com/comhon-project/comhon/wiki/Getting-started#simple-model)). Local types are concerned by namespace, they must be defined without namespace but you have to refer to them using fully qualified name or relative name.

For example we suppose that model `Person` namespace is prefixed by `Test` and it's fully qualified name is `Test\Person`. The fully qualified name of model `Tattoo` might be `Test\Person\Tattoo` and we could refer to it in manifest `Person` by using fully qualified name `\Test\Person\Tattoo` or relative name `Tattoo`.
```XML
<type name="Tattoo" extends="\Test\Person\BodyArt">
<!-- ... -->
</type>
<!-- ... -->
<property name="tattoo" type="\Test\Person\Tattoo"/>
```
is equivalent to 
```XML
<type name="Tattoo" extends="BodyArt">
<!-- ... -->
</type>
<!-- ... -->
<property name="tattoo" type="Tattoo"/>
```

In php sources you have to always use fully qualified name and you have to omit first backslash : 
```PHP
$personModel = ModelManager::getInstance()->getInstanceModel('Test\Person');
$tattooModel = ModelManager::getInstance()->getInstanceModel('Test\Person\Tattoo');

$person = new ComhonObject('Test\Person');
$tattoo = new ComhonObject('Test\Person\Tattoo');
```

# Autoloading
[Comhon!]() use autoloading to find and load manifests (like PHP does to find classes). Actually manifests are loaded only if needed. To do so you have to define your autoloading in [Configuration](https://github.com/comhon-project/comhon/wiki/Configuration) file.

#### Examples
We want to have two different directories to store our manifests. We may have a config file that look like : 
```JSON
{
  "autoload": {
    "manifest":{
      "Test":"../relative/path/to/manifests/test",
      "Tutorial":"/absolute/path/to/manifests/tutorial"
    }
  }
}
```
* All manifest described in directory `../relative/path/to/manifests/test` will have namespace prefixed by `Test`;
* All manifest described in directory `/absolute/path/to/manifests/tutorial` will have namespace prefixed by `Tutorial`;

In file system each manifest must respect following rules :
* manifest is contained in directory and the directory name must correspond to the model name 
* manifest file must be named `manifest.json` or `manifest.xml` (depends on manifest format defined in [Configuration](https://github.com/comhon-project/comhon/wiki/Configuration) file)

#### Examples
* We want to add a manifest to describe model `Person` in namespace `Test`, it must be saved at: 
```
../relative/path/to/manifests/test/Person/manifest.json
or
../relative/path/to/manifests/test/Person/manifest.xml
```
* We want to add a manifest to describe model `Guitare` in namespace `Tutorial\Instrument`, it must be saved at : 
```
/absolute/path/to/manifests/tutorial/Instrument/Guitare/manifest.json
or
/absolute/path/to/manifests/tutorial/Instrument/Guitare/manifest.xml
```

# Manifest Person example
```XML
<manifest version="3.0" object="\Comhon\Object\Person">
    <types>
        <type name="BodyArt">
            <properties>
                <property type="string" name="type"/>
                <property type="string" name="location"/>
            </properties>
        </type>
        <type name="Tattoo">
            <extends>
                <type>BodyArt</type>
            </extends>
            <properties>
                <property is_foreign="1" type="\Test\Person" name="tattooArtist"/>
            </properties>
        </type>
        <type name="Piercing">
            <extends>
                <type>BodyArt</type>
            </extends>
            <properties>
                <property is_foreign="1" type="\Test\Person" name="piercer"/>
            </properties>
        </type>
    </types>
    <properties>
        <property type="integer" is_id="1" name="id"/>
        <property type="string" name="firstName"/>
        <property type="string" name="lastName"/>
        <property type="dateTime" name="birthDate"/>
        <property is_foreign="1" type="\Test\Place" name="birthPlace"/>
        <property is_foreign="1" type="\Test\Person" name="bestFriend"/>
        <property is_foreign="1" type="\Test\Person\Man" name="father"/>
        <property is_foreign="1" type="\Test\Person\Woman" name="mother"/>
        <property is_foreign="1" type="array" name="children">
            <values type="\Test\Person" name="child"/>
        </property>
        <property is_foreign="1" type="array" name="homes">
            <values type="\Test\Home" name="home"/>
        </property>
        <property type="array" name="bodyArts">
            <values type="BodyArt" name="bodyArt"/>
        </property>
    </properties>
</manifest>
```
```JSON
{
    "version": "3.0",
    "object": "\\Comhon\\Object\\Person",
    "types": [
        {
            "name": "BodyArt",
            "properties": [
                {
                    "name": "type",
                    "type": "string"
                },
                {
                    "name": "location",
                    "type": "string"
                }
            ]
        },
        {
            "name": "Tattoo",
            "extends": ["BodyArt"],
            "properties": [
                {
                    "name": "tattooArtist",
                    "type": "\\Test\\Person",
                    "is_foreign": true
                }
            ]
        },
        {
            "name": "Piercing",
            "extends": ["BodyArt"],
            "properties": [
                {
                    "name": "piercer",
                    "type": "\\Test\\Person",
                    "is_foreign": true
                }
            ]
        }
    ],
    "properties": [
        {
            "name": "id",
            "type": "integer",
            "is_id": true
        },
        {
            "name": "firstName",
            "type": "string"
        },
        {
            "name": "lastName",
            "type": "string"
        },
        {
            "name": "birthDate",
            "type": "dateTime"
        },
        {
            "name": "birthPlace",
            "type": "\\Test\\Place",
            "is_foreign": true
        },
        {
            "name": "bestFriend",
            "type": "\\Test\\Person",
            "is_foreign": true
        },
        {
            "name": "father",
            "type": "\\Test\\Person\\Man",
            "is_foreign": true
        },
        {
            "name": "mother",
            "type": "\\Test\\Person\\Woman",
            "is_foreign": true
        },
        {
            "name": "children",
            "type": "array",
            "values": {
                "type": "\\Test\\Person",
                "name": "child"
            },
            "is_foreign": true
        },
        {
            "name": "homes",
            "type": "array",
            "values": {
                "type": "\\Test\\Home",
                "name": "home"
            },
            "is_foreign": true
        },
        {
            "name": "bodyArts",
            "type": "array",
            "values": {
                "type": "BodyArt",
                "name": "bodyArt"
            }
        }
    ]
}
```