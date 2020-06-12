# Table of Contents
1. [Preamble](https://github.com/comhon-project/comhon/wiki/Serialization#preamble)
1. [Serialization manifest](https://github.com/comhon-project/comhon/wiki/Serialization#serialization-manifest)
   1. [Version](https://github.com/comhon-project/comhon/wiki/Serialization#version)
   1. [Name](https://github.com/comhon-project/comhon/wiki/Serialization#name)
   1. [Serialization node](https://github.com/comhon-project/comhon/wiki/Serialization#serialization-node)
   1. [Serializations settings](https://github.com/comhon-project/comhon/wiki/Serialization#serialization-settings)
      1. [File](https://github.com/comhon-project/comhon/wiki/Serialization#file)
         1. [JSON File](https://github.com/comhon-project/comhon/wiki/Serialization#json-file)
         1. [XML File](https://github.com/comhon-project/comhon/wiki/Serialization#xml-file)
         1. [Manifest explanation](https://github.com/comhon-project/comhon/wiki/Serialization#manifest-explanation)
      1. [Sql Table](https://github.com/comhon-project/comhon/wiki/Serialization#sql-table)
   1. [Serialization unit class](https://github.com/comhon-project/comhon/wiki/Serialization#serialization-unit-class)
   1. [Inheritance key](https://github.com/comhon-project/comhon/wiki/Serialization#inheritance-key)
   1. [properties node](https://github.com/comhon-project/comhon/wiki/Serialization#properties-node)
      1. [Serialization name](https://github.com/comhon-project/comhon/wiki/Serialization#serialization-name)
      1. [Serialization names](https://github.com/comhon-project/comhon/wiki/Serialization#serialization-names)
1. [Inheritance](https://github.com/comhon-project/comhon/wiki/Serialization#inheritance)
1. [Autoloading](https://github.com/comhon-project/comhon/wiki/Serialization#autoloading)
1. [Serialization Person example](https://github.com/comhon-project/comhon/wiki/Serialization#serialization-person-example)

# Preamble
A Serialization is attached to a model and permit to serialize/deserialize (save/load) objects in/from a specific output/input. For example you have defined a manifest `Test\Person` and you want to serialize persons in sql database. To do so, you have to define table name and database connection by building `serialization manifest` file. 

When it's done, you're able to serialize/deserialize objects. for more details see [Object serialization](https://github.com/comhon-project/comhon/wiki/Object-management#object-serialization) chapter. 

# Serialization manifest
Serializations manifests may be defined in XML or JSON format (depends on manifest format defined in [Configuration](https://github.com/comhon-project/comhon/wiki/Configuration) file). For each example we will illustrate XML and JSON format.  
## Version
In this file you have to specify the serialization manifest version to determine witch parser will be used to parse the document. There is currently two allowed version `2.0` and `3.0`. Only version `3.0` is documented.
```XML
<manifest version="3.0"/>
```
```JSON
{
    "version": "3.0"
}
```
## Name
You have to specify the manifest `name`. The name must be a fully qualified name, in other words it must contain namespace.  
```XML
<manifest version="3.0" name="Test\Person"/>
```
```JSON
{
    "version": "3.0",
    "name": "Test\\Person"
}
```
Warning! due to JSON format you have to put double slash (`\\`).
## Serialization node
Serialization node contain the informations on the way you want to serialize objects (in SQL database, in json file...).
There are three way to define the serialization to use for related model objects : 
* the serialization settings with node `settings`.
```JSON
{
    "name": "Test\\MyModel",
    "version": "3.0",
    "serialization": {
        "settings": {
            "dir_path": ".\/my_dir",
            "file_name": "file.json",
            "__inheritance__": "Comhon\\File\\JsonFile"
        }
    }
}
```
* the serialization settings with node `foreign_settings`.
```JSON
{
    "name": "Test\\MyModel",
    "version": "3.0",
    "serialization": {
        "foreign_settings": {
            "id": "`person`",
            "__inheritance__": "Comhon\\SqlTable"
        }
    }
}
```
* the serialization unit class with attribute `serialization_unit_class`.
```JSON
{
    "name": "Test\\MyModel",
    "version": "3.0",
    "serialization": {
        "serialization_unit_class": "\\My\\FullyQualifiedName\\Serialization\\Class"
    }
}
```
## Serialization settings
Serialization settings are described by their own manifest and are instanciated as Comhon Objects. Now we will describe and explain all availables serializations settings.
### File 
File serialization permit to store objects in files. It is available only for objects that have id property. It is attached to model `Comhon\File` that is described by manifest [here](https://github.com/comhon-project/comhon/blob/master/src/Comhon/Manifest/Collection/Manifest/File/). In fact, `Comhon\File` is not usable to serialize an object (consider it like an abstract class), but there are serializations that extends from this one : `Comhon\JsonFile` and `Comhon\XmlFile`.  
A `Comhon\File` serialization must be described in `settings` node (`foreign_settings` is not available).
#### JSON file 
This serialization permit to store objects in JSON files. It is available only for objects that have id property. It is attached to model `Comhon\JsonFile` that is described by manifest [here](https://github.com/comhon-project/comhon/blob/master/src/Comhon/Manifest/Collection/Manifest/JsonFile/).
#### XML file
This serialization permit to store objects in XML files. It is available only for objects that have id property. It is attached to model `Comhon\XmlFile` that is described by manifest [here](https://github.com/comhon-project/comhon/blob/master/src/Comhon/Manifest/Collection/Manifest/XmlFile/).
#### Manifest explanation
As said before, `Comhon\JsonFile` and `Comhon\XmlFile` extends from `Comhon\File` manifest. In fact they are exactly the same, they have two properties inherited from `Comhon\File` : 
* `dir_path` that define the folder where files will be stored
* `file_name` that define the names of files that will store all serialized objects

Each object will be serialized in intermediate folder identified by the object id.

#### Example
Model `Test\\MyModel` has following serialization file : 
```JSON
{
    "name": "Test\\MyModel",
    "version": "3.0",
    "serialization": {
        "settings": {
            "dir_path": "\/asolute\/path\/to\/folder",
            "file_name": "file_name.json",
            "__inheritance__": "Comhon\\File\\XmlFile"
        }
    }
}
```
An object attached to model `Test\\MyModel` with id `an_id`, will be saved in file at : 
```
/asolute/path/to/folder/an_id/file_name.json
```

### Sql Table
This serialization permit to store objects in SQL database. It is attached to model `Comhon\SqlTable` that is described by manifest [here](https://github.com/comhon-project/comhon/blob/master/src/Comhon/Manifest/Collection/Manifest/SqlTable/).  
A `Comhon\SqlTable` serialization may be described in `settings` node or `foreign_settings` node.

Model `Comhon\SqlTable` has two properties : 
* `name` that define the table name (specify schema `my_schema.my_table` if you use a postgresql database)
* `database` that define the database that own the table.  

Let's explain `database` property :  
It is attached to model `Comhon\SqlDatabase` that is described by manifest [here](https://github.com/comhon-project/comhon/blob/master/src/Comhon/Manifest/Collection/Manifest/SqlDatabase/).  
It is a foreign property so it contain only an id that refer to a database object serialized elsewhere. 

In `Comhon\SqlDatabase` manifest you can see a property `DBMS`, it permit to identify your database management system. [Comhon!]() currently manage followings DBMS : 
* mysql
* pgsql

`Comhon\SqlTable` and `Comhon\SqlDatabase` have their own serialization. Actually they use JSON file serialization. SQL tables descriptions MAY be serialized in json file and database(s) descriptions MUST be serialized in JSON files. Take a look at [Configuration](https://github.com/comhon-project/comhon/wiki/Configuration) page to see in which folder these Json files are saved and how to configure it.

* Sql tables MAY be saved in files named `table.json` in intermediate folder named with table id (id property is the table name)
* Sql databases MUST be saved in files named `database.json` in intermediate folder named with database id

#### Example
A right sql serialization file looks like : 

```JSON
{
    "name": "Test\\MyModel",
    "version": "3.0",
    "serialization": {
        "settings": {
            "table": "my_table",
            "database": "my_db",
            "__inheritance__": "Comhon\\SqlTable"
        }
    }
}
```
or 
```JSON
{
    "name": "Test\\MyModel",
    "version": "3.0",
    "serialization": {
        "foreign_settings": {
            "id": "my_table",
            "__inheritance__": "Comhon\\SqlTable"
        }
    }
}
```
In case of using `foreign_settings` node, the table `my_table` object must be serialized in a file that would looks like : 
```JSON
{
    "table": "my_table",
    "database": "my_db"
}
```
In both case, you must define the database informations in a file that would looks like : 
```JSON
{
    "id": "my_db",
    "DBMS": "mysql",
    "host": "localhost",
    "name": "database",
    "user": "my_user",
    "password": "my_passord",
    "options": {
        "charset": "utf8",
        "timezone": "UTC"
    }
}
```
* Path to table file would looks like : `/my/configured/tables/path/my_table/table.json`.
* Path to database file would looks like : `/my/configured/databases/path/my_db/database.json`.

[Comhon!]() is optimized to load only one time serializations. For example if you have two tables that refer the same database, and if you use them in a single script execution, tables will share the same instance of database.

## Serialization unit class
You can define your own serialization by using a PHP class. To do so, you have to specify `serialization_unit_class` attribute.
```JSON
{
    "name": "Test\\MyModel",
    "version": "3.0",
    "serialization": {
        "serialization_unit_class": "\\My\\FullyQualifiedName\\Serialization\\Class"
    }
}
```
Your class MUST be an instance of [SerializationUnit](https://github.com/comhon-project/comhon/blob/master/src/Comhon/Serialization/SerializationUnit.php) so it must directly or indirectly extends from it. And it must contain at least `saveObject`, `loadObject`, `deleteObject` and `hasIncrementalId` methods.

Your class may extends [ValidatedSerializationUnit](https://github.com/comhon-project/comhon/blob/master/src/Comhon/Serialization/ValidatedSerializationUnit.php). This class automatically verify if given object in parameter may use current serialization. In this case your class must contain at least `getType`, `_saveObject`, `_loadObject`, `_deleteObject` and `hasIncrementalId` methods.

## Inheritance key
this information is used if you have several models that have the same serialization. It permit to bind model with deserialized object.

For example you have a SQL table `person` with a column `gender` that permit to differentiate men and women, and you have defined manifests of `Test\Person\Woman` and `Test\Person\Man` that extends `Test\Person`. You have to define inheritance key as `gender` to bind `Test\Person\Woman` or `Test\Person\Man` model to deserialized object.
```XML
<manifest name="Test\Person" version="3.0">
  <serialization inheritance_key="gender">
    <foreign_settings id="`person`" __inheritance__="Comhon\SqlTable"/>
  </serialization>
</manifest>
```
```JSON
{
    "name": "Test\\Person",
    "version": "3.0",
    "serialization": {
        "inheritance_key": "gender",
        "foreign_settings": {
            "id": "`person`",
            "__inheritance__": "Comhon\\SqlTable"
        }
    }
}
```
`inheritance_key` will be automatically set during serialization (save) and automatically taken in account during deserialzation (load).
Note that `inheritance_key` value must be an existing model name.
```
/------------------------------------------------\
| firstname | lastname | age | gender            |
|------------------------------------------------|
| jane      | doe      | 24  | Test\Person\Woman |
| john      | doe      | 12  | Test\Person\Man   |
\------------------------------------------------/
```
## properties node
`properties` node is a list of properties. Each property node refer to a property in corresponding Model.  
For the following explanations we will build a serialization `Person` like example.
### Serialization name
some serialization doesn't manage certain characters so you can replace a property name when you serialize your Object. For example `pgsql` doesn't manage columns names with uppercase (*), so if you have a property name `APropertyName` you can define a serialization name `a_property_name` that will match with your column name.  

(*) **Important !** In fact `pgsql` allow columns names with uppercase by adding `"` to escape column name. But [Comhon]() will not escape columns names during request because it would complicate execution and there's no reason not to follow `pgsql` standard.

```XML
<manifest version="2.0">
    <serialization type="Comhon\SqlTable" id="person"/>
    <properties/>
        <firstName serializationName="first_name"/>
    </properties>
</manifest>
```
```JSON
{
    "version": "2.0",
    "serialization": {
        "type": "Comhon\\SqlTable",
        "id": "person"
    },
    "properties": {
        "firstName": {
            "serializationName": "first_name"
        }
    }
}
```
`serializationName` can't coexist with `serializationNames`.
### Serialization names
Serialization names is available only for foreign properties that have a model with several id properties. It might be used when object is serialized in database table that contain composite foreign key(s) (foreign key with several columns).
```XML
<manifest version="2.0">
    <serialization type="Comhon\SqlTable" id="my_table"/>
    <properties/>
        <my_foreign_property_with_several_id>
            <serializationNames>
                <id1>my_column_foreign_id_one</id1>
                <id2>my_column_foreign_id_two</id2>
            </serializationNames>
        </my_foreign_property_with_several_id>
    </properties>
</manifest>
```
```JSON
{
    "version": "2.0",
    "serialization": {
        "type": "Comhon\\SqlTable",
        "id": "my_table"
    },
    "properties": {
        "my_foreign_property_with_several_id": {
            "serializationNames": {
                "id1": "my_column_foreign_id_one",
                "id2": "my_column_foreign_id_one_two"
            }
        }
    }
}
```
`serializationNames` can't coexist with `serializationName`.

# Inheritance
If a model inherit from another, it will inherit it serialization automatically. So if you want to keep same serialization you don't have to create a serialization manifest for inherited model. For example We can define a serialization on `Person` model, and `Woman` and `Man` will have automatically same serialization. Model `Person` shouldn't be serializable (attribute `is_serializable` should be omited  or set to false on `Person` manifest). 

If you want a different serialization for inherited model you just have to create a serialization manifest and define serialization settings for this model, it will overwrite parent serialization.

If a model inherit from several models (multiple inheritance), it will inherit the serialtization of the first parent model.

# Autoloading
As [manifests](https://github.com/comhon-project/comhon/wiki/Manifest#autoloading), serializations manifests are autoloaded. All serializations manifests files must be named `serialization.json` or `serialization.xml` (depends on manifest format defined in [Configuration](https://github.com/comhon-project/comhon/wiki/Configuration) file).

**Important !!!** A serialization manifest is loaded only if corresponding manifest has attribute `is_serializable` set to `true` (see [Manifest page](https://github.com/comhon-project/comhon/wiki/Manifest#serializable)). 

By default [Comhon!]() will search serialization manifest file in same folder than manifest file.  
For example if manifest is at : 
```
/my/directory/manifests/Person/manifest.json
```
[Comhon!]() will search serialization manifest at : 
```
/my/directory/manifests/Person/serialization.json
```

If you want to store serializations manifests in a different directory than manifest you can do so by specifying a directory for serializations manifests in [Configuration](https://github.com/comhon-project/comhon/wiki/Configuration) file.  

For example : 
```
"autoload": {
  "manifest":{
    "Test":"../manifests/manifest"
  },
  "serialization":{
    "Test":"../manifests/serialization"
  }
}
```
manifests in namespace `Test` are stored in directory : 
```
../manifests/manifest
```
serializations manifests in namespace `Test` are stored in directory : 
```
../manifests/serialization
```
If serialization manifest file is found, A serialization instance will be attached to model instance. And you will be able to serialize/deserialize objects.

# Serialization Person example
```XML
<manifest version="2.0">
        <serialization type="Comhon\SqlTable" inheritanceKey="gender" id="person"/>
        <properties>
            <firstName serializationName="first_name"/>
            <birthPlace serializationName="birth_place"/>
            <father serializationName="father_id"/>
            <mother serializationName="mother_id"/>
            <children>
                <aggregations>
                    <aggregation>mother</aggregation>
                    <aggregation>father</aggregation>
                </aggregations>
            </children>
            <homes>
                <aggregations>
                    <aggregation>owner</aggregation>
                </aggregations>
            </homes>
        </properties>
</manifest>
```
```JSON
{
    "version": "2.0",
    "serialization": {
        "type": "Comhon\\SqlTable",
        "inheritanceKey": "gender",
        "id": "person"
    },
    "properties": {
        "firstName": {
            "serializationName": "first_name"
        },
        "birthPlace": {
            "serializationName": "birth_place"
        },
        "father": {
            "serializationName": "father_id"
        },
        "mother": {
            "serializationName": "mother_id"
        },
        "children": {
            "aggregations": [
                "mother",
                "father"
            ]
        },
        "homes": {
            "aggregations": [
                "owner"
            ]
        }
    }
}
```