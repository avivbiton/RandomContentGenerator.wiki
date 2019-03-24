## Getting Started
Download one of the versions below and include it in your project.  
[Minified](#) (SOON, For now just include the full source) 
  
OR Install using NPM:  
`npm i RandomContentGenerator` (NOT YET AVAILABLE ON NPM DO NOT USE)

### Basic Usage  

First, you will have to a schema.  
Schema tells RCG how to generate content, simple as that.  
Here is an example of a very basic schema:  
```json
    {

        "fields": {
            "creatureName": ["Dragon", "Troll", "Lich"],
            "type": ["fire", "water", "earth"],
            "effect": ["Increased move speed", "Increased attack speed", "Increased health"]
        }
    }
```

You can choose how you store this schema (object / JSON file).  
Next, you just create a new instance of ContentGenerator and call build();

```javascript
let gen = new ContentGenerator(exampleSchema);
console.log(gen.build());
```  
  
Here we've used a very simple schema which basically picks something at random.   
To start making Schemas and understanding the library see [Creating and understanding Schemas and Parsers](https://github.com/avivbiton/RandomContentGenerator/wiki/Creating-and-understanding-Schemas-and-Parsers)