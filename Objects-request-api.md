# Table of contents
1. [Preamble](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Objects-request-api#preamble)
1. [Dataset](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Objects-request-api#dataset)
1. [Simple object request](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Objects-request-api#simple-object-request)
1. [Intermediate objects request](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Objects-request-api#intermediate-objects-request)
1. [Advanced objects request](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Objects-request-api#advanced-objects-request)
1. [Order, offset and limit](https://github.com/jeanphilippe-p/ObjectManagerLib/wiki/Objects-request-api#order-offset-and-limit)

# Preamble
[Comhon!]() api permit to retrieve any object that have an associated manifest. The entry point of api is the class `ObjectService`.  
All requests returns will contain a success status and a result if success, otherwise a message error and code error
(All error codes are listed in class `Comhon\Exception\ConstantException`).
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
        "code": 700
    }
}
```
# Dataset
To have a better comprehension we will define some manifest and serialized object

## Person
### Manifest
```XML
<manifest version="2.0">
    <properties>
        <property type="integer" is_id="1" name="id"/>
        <property type="string" name="firstName"/>
        <property type="string" name="lastName"/>
        <property is_foreign="1" type="\place" name="birthPlace"/>
        <property is_foreign="1" type="\man" name="father"/>
        <property is_foreign="1" type="\woman" name="mother"/>
        <property is_foreign="1" type="array" name="children">
            <values type="\person" name="child"/>
        </property>
        <property is_foreign="1" type="array" name="houses">
            <values type="\house" name="house"/>
        </property>
    </properties>
</manifest>
```
### Serialization
```XML
<manifest>
    <serialization type="sqlTable">person</serialization>
    <properties>
        <birthPlace serializationName="birthPlace_id"/>
        <father serializationName="father_id"/>
        <mother serializationName="mother_id"/>
        <children>
            <compositions>
                <composition>mother</composition>
                <composition>father</composition>
            </compositions>
        </children>
        <houses>
            <compositions>
                <composition>owner</composition>
            </compositions>
        </houses>
    </properties>
</manifest>
```
### Serialized object
| id | firstName | lastName | birthPlace_id | father_id | mother_id |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | john | doe | 1 |  |  | 
| 2 | jane | doe | 2 |  |  |
| 3 | marie | doe | 3 | 1 | 2 |
| 4 | philippe | doe | 3 | 1 | 2 |
| 5 | emilie | doe | 2 | 1 |  |
| 6 | walter | doe | 2 |  | 5 |
| 7 | jesse | doe | 2 |  | 5 |

## House
### Manifest
```XML
<manifest>
    <properties>
        <property type="integer" id="1">id</property>
        <property type="float">surface</property>
        <property type="boolean">garden</property>
        <foreignProperty type="person">owner</foreignProperty>
    </properties>
</manifest>
```
### Serialization
```XML
<manifest>
    <serialization type="sqlTable">house</serialization>
    <properties>
        <owner serializationName="owner_id"/>
    </properties>
</manifest>
```
### Serialized object
| id | surface | garden | owner_id |
| :---: | :---: | :---: | :---: |
| 1 | 110 | false | 1 | 
| 2 | 130 | true | 2 |
| 3 | 120 | true | 2 |

## Place
### Manifest
```XML
<manifest>
    <properties>
        <property type="integer" id="1">id</property>
        <property type="integer">number</property>
        <property type="string">type</property>
        <property type="string">name</property>
        <property type="string">town</property>
    </properties>
</manifest>
```
### Serialization
```XML
<manifest>
    <serialization type="sqlTable">place</serialization>
    <properties/>
</manifest>
```
### Serialized object
| id | number | type | name | town |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 16 | street | main street | New York |
| 2 | 3 | street | second street | New York |
| 3 | 10 | avenue | Jean Moulin | Paris |

# Simple object request
Simple object request permit to retrieve one object by its model name and its id. It manage all type of serialization. You cannot use it if your model doesn't have id property(ies). If your model has several id properties you must specify them in a json encoded array, and order of values must be the same as order of id properties in manifest.
```PHP
$params        = new stdClass();
$params->model = 'person';
$params->id    = '1'; // for a model with several id properties -> $params->id = '[1,"id2",456]';
$result        = ObjectService::getObject($params);
```
Result will be something like : 
```JSON
{
    "success": true,
    "result": {
        "id": 1,
        "firstName": "john",
        "lastName": "doe",
        "birthPlace": "1",
        "children":"__UNLOAD__",
        "houses":"__UNLOAD__",
    }
}
```
`__UNLOAD__` is a specific value that indicates compositions are not loaded

# Intermediate objects request
Intermediate object request permit to retrieve several objects. **It manage only sql database serialization** (`sqlTable`).

## Use case 1
### States
I want houses  
-that have a surface supperior than 90 m“ or with a garden  
-and that have an owner called marie or jane, and born in second street New York  

### Request 
```JSON
{
    "model" : "house",
    "logicalJunction" : {
        "type" : "conjunction",
        "logicalJunctions" : [
            {
                "type" : "disjunction",
                "literals" : [
                    {
                        "model"    : "house",
                        "property" : "surface",
                        "operator" : ">",
                        "value"    : 90
                    },
                    {
                        "model"    : "house",
                        "property" : "garden",
                        "operator" : "=",
                        "value"    : true
                    }
                ]
            }
        ],
        "literals" : [
            {
                "model"    : "person",
                "property" : "firstname",
                "operator" : "=",
                "value"    : ["marie","jane"]
            },
            {
                "model"    : "place",
                "property" : "name",
                "operator" : "=",
                "value"    : "second street"
            },
            {
                "model"    : "place",
                "property" : "town",
                "operator" : "=",
                "value"    : "New York"
            }
        ]
    }
}
```

### Result 
```JSON
{
    "success": true,
    "result": [
        {
            "id": 2,
            "surface": 130,
            "garden": true,
            "owner": 2
        },
        {
            "id": 3,
            "surface": 120,
            "garden": true,
            "owner": 2
        }
    ]
}
```

### Explanations
In intermediate request you don't have to specify relations between differents models, [Comhon!]() api will find them automaticaly (relations between models permit to construct sql joins).
Your request must have : 
- a `model`
- a `literal` or a `logicalJunction` (for a group of literals)

#### Literal
A literal represent a condition in data base request, something like `WHERE ... (foo = 'bar')`  
In intermediate request, literal must have following properties : 
- model
- property
- operator (managed operators : `=`,`<>`,`<`,`>`,`<=`,`>=`)
- value

#### Logical Junction
A logical jonction is a group of several literals and/or sub logical jonctions, something like `WHERE ... ((foo = 'bar') AND (bar = 'foo'))`.  
The type determine if literals are linked by `AND` or `OR`
- disjonction : `OR`
- conjonction : `AND`

#### Logical Form
the logical form of previous request would be : `(a ∨ b) ∧ c ∧ d ∧ e`

## Use case 2
### States
I want persons  
-named Paul or john  
-and which have between 2 and 6 grandchildren

### Request 
```JSON
{
    "model" : "house",
    "logicalJunction" : {
    "type" : "conjunction",
        "literals" : [
            {
                "model"    : "person",
                "property" : "firstName",
                "operator" : "=",
                "value"    : ["Paul", "john"]
            },
            {
                "model"     : "person",
                "queue"     : {
                    "property" : "children", 
                    "child" : {
                        "property" : "children"
                    }
                },
                "havingLogicalJunction" : {
                    "type" : "conjunction",
                    "literals" : [
                        {
                            "function" : "COUNT",
                            "operator" : ">",
                            "value"    : 2
                        },
                        {
                            "function" : "COUNT",
                            "operator" : "<",
                            "value"    : 6
                        }
                    ]
                }
            }
        ]
    }
}
```

### Result 
```JSON
{
    "success": true,
    "result": [
        {
            "id": 1,
            "firstName": "john",
            "lastName": "doe",
            "birthPlace": "1",
            "children":"__UNLOAD__",
            "houses":"__UNLOAD__",
        }
     ]
}
```

### Explanations
A literal can contain "having literal(s)" instead of a simple desciption of condition (property, operator, value).
To describe it, a literal must have : 
- a `queue`
- a `havingLiteral` or a `havingLogicalJunction` (for a group of having literals)

#### Queue
A queue permit to know on which node you want to apply your having condition(s). The queue is an imbrication of several objects describing : a property (`property`) and its possible child (`child`)

#### Having Literal
A having literal represent a condition in data base request, something like `HAVING ... COUNT(foo) = bar`  
Having literal must have following properties : 
- function (managed function : `SUM`,`AVG`,`MAX`,`MIN`,`COUNT`)
- property (except for `COUNT` function)
- operator (managed operators : `=`,`<>`,`<`,`>`,`<=`,`>=`)
- value

#### Limitations
- Imagine we want to add a property `address` to model `house` and this property would have type `place` (same type as property `birthPlace` in model `person`). Now we want a person born in certain place or a person that have a house in certain place. But this request case is impossible to resolve in intermediate request because we are not able to determine on which property apply the literal (literal only describe model). Fortunately we can manage this problem with advanced request.
- sql request building via Intermadiate request can take more time than via advanced request. However that can be negligible compared sql query execution time. It depend on your database size and complexity.

# Advanced objects request
Advanced objects request permit to retrieve several objects. **It manage only sql database serialization** (`sqlTable`).  
In advanced objects request you must define relations between properties linked to a literal. These relations are display in a graph (actually in a tree) which each node is a property except root node that is your requested model object. And each literals refer to a node of this graph.

## Use case 2
### States
I want persons  
-that have a grandson named walter  
-and that have a house without garden

### Request 
```JSON
{
    "tree" : {
        "model"   : "person",
        "id"      : "p1",
        "children" : [
            {
                "property" : "houses",
                "id"       : "houses"
            },
            {
                "property" : "children",
                "id"       : "p2",
                "children"  : [
                    {
                        "property" : "children",
                        "id"       : "p3"
                    }
                ]
            }
        ]
    },
    "logicalJunction" : {
        "type" : "conjunction",
        "literals" : [
            {
                "node"     : "p3",
                "property" : "firstName",
                "operator" : "=",
                "value"    : "walter"
            },
            {
                "node"     : "houses",
                "property" : "garden",
                "operator" : "=",
                "value"    : false
            }
        ]
    }
}
```

### Explanations

#### The graph (tree)

To have a better compehension here is the tree in more visual way : 
```
                  person (p1)
           ___________|__________
          |                      |
    children (p2)          houses (houses)
          |
    children (p3)
```

#### Literal
As we can see in request, each node in tree has an id. Literals refere to this node id instead of model name like it's done in intermediate objects request. This permit to know exactly on wich node we want to apply literal.

# Order, offset and limit
- We can order result objects. Order can be applied on one or several properties of reqested model. We can order in ascendant or descendant way (`ASC` or `DESC`).
- We can apply a limit of returned objects
- We can apply an offset to return objects from a certain range

To apply limit or offset we must specify order too. Actually if order is not specified, two same objects requests can return objects in different order, so returned objects may not be the same with a limit.

Example : I want five persons maximum, from third person, order by their firstname
```JSON
{
    "model" : "person",
    "maxLength" : 5,
    "offset" : 3,
    "order" : [{"property":"firstName", "type":"ASC"}]
}
```