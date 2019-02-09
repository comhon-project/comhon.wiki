# Table of content
1. [Linux / Mac OS X](https://github.com/comhon-project/comhon/wiki/Installation#linux--mac-os-x)
1. [Windows](https://github.com/comhon-project/comhon/wiki/Installation#windows)
1. [Configurations](https://github.com/comhon-project/comhon/wiki/Installation#configurations)

# Linux / Mac OS X
* Install [Comhon!]() with Composer ([comhon-project/comhon](https://packagist.org/packages/comhon-project/comhon)).
* Create configuration file named `config.json`. By default [Comhon!]() will search it in folder where you have launched your script. But you may configure where configuration file must be searched.
* Fill configuration file with some informations (explained in next chapter).

You're done! Now you can use [Comhon!]() framework.

# Windows
Not supported for the moment. By the way you can follow Linux/Mac instructions, that should work.

# Configurations
[Comhon!]() allow you to set some configurations.

## Example
```JSON
{
  "manifestFormat": "json",
  "autoload": {
    "manifest":{
      "Test":"../manifests/manifest"
    },
    "serialization":{
      "Test":"../manifests/serialization_pgsql"
    }
  },
  "regexList":"./regex.json",
  "sqlTable": "./table",
  "sqlDatabase": "./database",
  "dateTimeFormat": "c",
  "database": {
    "charset": "utf8",
    "timezone": "UTC"
  }
}
```
## Explanation
We will explain one by one each available configurations. But before we have to explain configurations that describe a path. Each path may be absolute or relative. A path is considered as relative only if path begin with a `.` (or `..`). A relative path is relative to configuration file.
#### manifestFormat
Define in wich format you have defined your [Manifests](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest) and [Serialization](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Serialization).
Allowed format are `json` and `xml` (default `json`)
#### autoload
Define namespaces prefixes and path where Manifests and Serialization must be found. See [Manifests](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Manifest) and [Serialization](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Serialization) pages for more informations.
#### regexList
Define path where regex list file must be found. Actually you may define some regex to validate values (see [pattern](https://github.com/comhon-project/comhon/wiki/Manifest#pattern)). 
#### sqlTable
Define path to directory that contain all your sql tables informations. By default [Comhon!]() will look into folder named `table` in folder where your script is launched. 
#### sqlDatabase
Define path to directory that contain all your sql databases informations. By default [Comhon!]() will look into folder named `database` in folder where your script is launched.
#### dateTimeFormat
Define default date time format to use when import/export datetimes values (default `c`).
#### database
Define some informations to configure database connection : 
* charset
* timezone

