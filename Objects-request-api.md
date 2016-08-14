# Table of contents
1. [Preamble] (https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Objects-request-api#preamble)
1. [Dataset] (https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Objects-request-api#dataset)
2. [Simple object request] (https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Objects-request-api#simple-object-request)
3. [Intermediate objects request] (https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Objects-request-api#intermediate-objects-request)
4. [Advanced objects request] (https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Objects-request-api#advanced-objects-request)

# Preamble
[Comhon!] () api permit to retrieve any object that have an associated manifest. The entry point of api is the class `ObjectService`.  
All requests returns will contain a success status and a result if success, otherwise a message error and stack trace error.
```JSON
{
    "success": true,
    "result": "..."
}
```
```JSON
{
    "success":false,
    "error":{
        "message":"request doesn't have model",
        "trace":["...","..."]
    }
}
```
# Dataset
To have a better comprehension we will define some manifest and serialized object

## Person
### Manifest
```XML
<manifest>
    <properties>
        <property type="string" id="1">id</property>
        <property type="string">firstName</property>
        <property type="string">lastName</property>
        <foreignProperty type="place">birthPlace</foreignProperty>
        <foreignProperty type="person">father</foreignProperty>
        <foreignProperty type="person">mother</foreignProperty>
        <foreignProperty type="array">
            <name>children</name>
            <values type="person" name="child"/>
        </foreignProperty>
        <foreignProperty type="array">
            <name>houses</name>
            <values type="house" name="house"/>
        </foreignProperty>
    </properties>
</manifest>
```
### Serialization
### Serialized object

## House
### Manifest
### Serialization
### Serialized object

# Simple object request
Simple object request permit to retrieve one object by its model name and its id. It manage all type of serialization. You cannot use it if your model doesn't have id property(ies). If your model has several id properties you must specify them in a json encoded array, and order of values must be the same as order of id properties in manifest.
```PHP
$params        = new stdClass();
$params->model = 'testDb';
$params->id    = '1'; // if several id properties -> $params->id = '[1,"id2",456]';
$result        = ObjectService::getObject($params);
```
Result will be something like : 
```JSON
{
    "success": true,
    "result": {
        "id": 1,
        "date": "2016-04-12T05:14:33+02:00",
        "att_object": {
            "att1": "v1",
            "att2": "v2"
        },
        "att1": "v3",
        "att2": 123
    }
}
```

# Intermediate objects request
Intermediate object request permit to retrieve several objects. **It manage only sql database serialization** (`sqlTable`).

# Advanced objects request
Advanced object request permit to retrieve several objects. **It manage only sql database serialization** (`sqlTable`).