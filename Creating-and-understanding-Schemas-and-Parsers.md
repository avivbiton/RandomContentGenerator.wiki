## Creating and understanding Schemas

Taking this 5-minute read will benefit you in understanding the library to be able to use/contribute to it effectively.  
  
## [Schema](https://github.com/avivbiton/RandomContentGenerator/wiki/Schema)
A schema is an object that is fed into a ContentGenerator to generate random content.  
It holds an array of Fields and global properties in order to be as customizable as possible. 

## [Field](https://github.com/avivbiton/RandomContentGenerator/wiki/Field)
When the ContentGenerator returns an object, the name of each property will be based on the name property of each field.  
Additionally, it also has a "data" property that is an object, this object will match against different Parsers to find the right one. (More about parsers below)

An Empty schema will look like this.
```json
{
    "fields": [

    ]
}
```  
 
## Parsers  
Parsers will use data objects (passed down from Fields) to find the right type of Parser, parse the text and returns the result. There are many types of Parsers. To use a specific parser, you need to match the data object according to the Parser's requirement. If the data object does not match any Parsers, it will throw an InvalidParser Error.  


### [Basic Parser](https://github.com/avivbiton/RandomContentGenerator/wiki/BasicParser)
Basic Parser is the most basic one, it can accept a string or an array of strings.  
However, it is usually desirable to pass it an array.  
Then the Parser will pick a random string out of the array.  

Let's say we are creating a card game! Our creativity is not the best at the moment, then let's add some fields.
``` json 
{
    "fields": [
        {
            "name": "Card Name",
            "data": "Awesome Spell"
        },
        {
            "name": "Description",
            "data": "Deal 10 damage to the opponent"
        }
    ]
}
```
Unsuprisingly, this is the result.  
``` {"card Name":"Awesome Spell!","Description":"Deal 10 damage opponent."} ```
  
We probably want more than that, let's give it an array of strings instead of a string.  
```json
{
    "fields": [
        {
            "name": "Card Name",
            "data": ["Awesome Spell", "Scary Spell", "Mega Card"]
        },
        {
            "name": "Description",
            "data": ["Deal 10 damage to the opponent", "Draw 5 Cards", "Heal 10 health"]
        }
    ]
}
```

And the result will be random each time we run it, an example of a result could be:
 
```{"card Name":"Mega Card","Description":"Draw 5 cards."}```
  
### [MinMax Parser](https://github.com/avivbiton/RandomContentGenerator/wiki/MinMaxParser)
MinMaxParser is straight forward, give it a min and max range it will return a number between min (inclusive) and max (exclusive)

Let's add a MinMaxParser it to our example.  

```json
{
    "fields": [
        {
            "name": "Card Name",
            "data": ["Awesome Spell", "Scary Spell", "Mega Card"]
        },
        {
            "name": "Description",
            "data": ["Deal 10 damage to the opponent", "Draw 5 Cards", "Heal 10 health"]
        },
        {
            "name": "Cost",
            "data": {
                "min": 0,
                "max": 11
            }
        }
    ]
}
```

The result:  
```{"Card Name":"Scary Spell","Description":"Heal 10 health.","Cost":"6"}```  
  
### Understanding parsers better  
Before we move on, I want to explain parsers a bit better to avoid errors showing up in your schema.  
When your schema file is read, it will search for a valid parser. Every parser has a required data it needs to be provided. If the required data is present on the field's data object (Name and type must match) it will select the first parser it finds.  Therefore, if you misspell a word, it will throw an error and show you where it was thrown. For example:  
If you misspelled and wrote "mir" instead of "min" you will get the following error:  
```
Parser is invalid or null due to invalid data object or schema. (No available parsers found compatible with the given data object)
 {"mir":0,"max":11}
```  
Each type of parser requires a different type of names and types. this information can be found parser documentation. (If you have found missing or outdated information, please make an issue about it).  
  
### Properties  
Properties allow you to have more control in your schema and also it allows you to mix parsers together.  
There are two types of properties: field properties (We call them just "properties") and global properties (explanation about them is found below).  
 
To define a property we need to add a property to the field's data object called "properties".  
First, let's convert our basic Parser to use an object instead of an array:

```json
{
    "fields": [
        {
            "name": "Card Name",
            "data": {
                "text": [
                    "Awesome Spell",
                    "Scary Spell",
                    "Mega Card"
                ]
            }
        },
        {
            "name": "Description",
            "data": [
                "Deal 10 damage to the opponent",
                "Draw 5 Cards",
                "Heal 10 health"
            ]
        },
        {
            "name": "Cost",
            "data": {
                "min": 0,
                "max": 11
            }
        }
    ]
}
```  
What we did here, instead of giving the field "Card Name" an array directly to it's data object, we gave it an object the basic parser can read. Now, let's add another field to the object called "properties".  
```json
{
    "fields": [
        {
            "name": "Card Name",
            "data": {
                "text": [
                    "@{0} Spell",
                    "@{0} Spell",
                    "@{0} Card"
                ],
                "properties": [
                    ["Awesome", "Weak"]
                ]
            }
        },
        {
            "name": "Description",
            "data": [
                "Deal 10 damage to the opponent",
                "Draw 5 Cards",
                "Heal 10 health"
            ]
        },
        {
            "name": "Cost",
            "data": {
                "min": 0,
                "max": 11
            }
        }
    ]
}
```  
The "properties" field accept an array, this array is used to index the properties (starting from 0)  
At the first index (index 0) we created a basic parser which picks text at random.  
To use the property we basically use the format:  
`@{i}`  
i = the index of the property.  
In the example, we are using 0 to get the first property (at index 0). 
  
Let's improve our schema by adding properties to the Description field.  
```json
{
    "fields": [
        {
            "name": "Card Name",
            "data": {
                "text": [
                    "@{0} Spell",
                    "@{0} Spell",
                    "@{0} Card"
                ],
                "properties": [
                    [
                        "Awesome",
                        "Weak"
                    ]
                ]
            }
        },
        {
            "name": "Description",
            "data": {
                "text": [
                    "Deal @{0} damage to the opponent",
                    "Draw @{1} Cards",
                    "Heal @{0} health"
                ],
                "properties": [
                    {
                        "min": 20,
                        "max": 51
                    },
                    {
                        "min": 1,
                        "max": 6
                    }
                ]
            }
        },
        {
            "name": "Cost",
            "data": {
                "min": 0,
                "max": 11
            }
        }
    ]
}
```  
Here in the properties, instead of making a basicParser we created a MinMaxParser.  
We are actually using two MinMaxParsers, one for the damage and one for card draws.  
Using two MinMaxParsers is just my choice, I could use only one, but I've decided to use two to get a more realistic result.


### Global Properties
Global Properties allows you to use the generated text across your entire schema.  
This is usually useful when you have a certain theme you need to stick with.  
There isn't much difference between regular properties besides the way we prefix them.  
In order to use the global property in your schema, you first need to define a property called "globalProperties" inside your Schema object.
The field accepts an array of objects.  
To inject one of the fields into your text, use the prefix ```@g{index}``` (replace index with the ID of the property)  

```json
{
    "fields": [
        {
            "name": "Card Name",
            "data": {
                "text": [
                    "@{0} @g{0} Spell",
                    "@{0} @g{0} Spell",
                    "@{0} @g{0} Card"
                ],
                "properties": [
                    [
                        "Awesome",
                        "Weak"
                    ]
                ]
            }
        },
        {
            "name": "Description",
            "data": {
                "text": [
                    "Deal @{0} @g{0} damage to the opponent",
                    "Draw @{1} Cards",
                    "Heal @{0} health"
                ],
                "properties": [
                    {
                        "min": 20,
                        "max": 51
                    },
                    {
                        "min": 1,
                        "max": 6
                    }
                ]
            }
        },
        {
            "name": "Cost",
            "data": {
                "min": 0,
                "max": 11
            }
        }
    ],
    "globalProperties": [
        [
            "Fire",
            "Frost",
            "Earth"
        ]
    ]
}
```
Here we've added one global property which uses a basic parser. It will pick one of the three at the start of the process and it will not change. Now every time we add the prefix ```@g{0}``` it will be either Fire, Frost or Earth but if we use it again throughout the schema it will remain the same value as before as the Parser will only kick once and the value will be saved.
Example results:  
```json
{
    "Creature Name": "Earth Dragon",
    "Attack": "7",
    "Description": "Deal bonus 129 Earth damage while attacking. Immune to Earth damage."
}
```

