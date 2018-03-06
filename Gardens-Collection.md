## Structure

```json
{
    "name" : "string",
    "location" : {
        "type" : "string: Point",
        "coordinates" : ["number", "number"]
    },
    "products" : [
        {
            "name" : "string",
            "type" : "string: vegetable, fruit, herb, ornamental, seed and seedbed",
            "quantity" : "number"
        }
    ],
    "owner" : {
        "name" : "string",
        "email" : "string"
    }
}
```

## Examples

```json
{
    "name" : "Cuevas",
    "location" : {
        "type" : "Point",
        "coordinates" : [ 
            -70.6307762861252, 
            -33.4707727526932
        ]
    },
    "products" : [ 
        {
            "name" : "tomato",
            "type" : "vegetable",
            "quantity" : 6
        }, 
        {
            "name" : "apple",
            "type" : "fruit",
            "quantity" : 3
        }, 
        {
            "name" : "chrysanthemum",
            "type" : "ornamental",
            "quantity" : 1
        }, 
        {
            "name" : "sunflower",
            "type" : "seed",
            "quantity" : 20
        }, 
        {
            "name" : "potato",
            "type" : "seedbed",
            "quantity" : 12
        }
    ],
    "owner" : {
        "name" : "Sebastián González",
        "email" : "brutalchrist@gmail.com"
    }
}
```

```json
{
    "name" : "Angelo",
    "location" : {
        "type" : "Point",
        "coordinates" : [ 
            -70.6411457061768, 
            -33.4509291211957
        ]
    },
    "products" : [ 
        {
            "name" : "chard",
            "type" : "vegetable",
            "quantity" : 6
        }, 
        {
            "name" : "orange",
            "type" : "fruit",
            "quantity" : 3
        }
    ],
    "owner" : {
        "name" : "Angelo Calvo",
        "email" : "angelo.calvoa@gmail.com"
    }
}
```