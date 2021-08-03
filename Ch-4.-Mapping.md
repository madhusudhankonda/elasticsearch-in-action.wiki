## Analyse movie's review comment
Let's say a user posted a review comment for a movie, which looks like this:

```
"review_comment": "The movie was sick!!! Hilarious :) :) and WITTY ;) a KiLLer 👍"
```
Our task is to test how Elasticsearch analyses this text. We can use a `_analyze` API for this purpose. The default analyzer is Standard Analyser, so let's analyse the above text using a Standard Analyser. 

### Using standard (default) analyser 
```
POST _analyze
{
  "text": "The movie was sick!!! Hilarious :) :) and WITTY ;) a KiLLer 👍"
}
```
The response is:`The movie was sick Hilarious and WITTY a KiLLer 👍`
### Using English analyser 
We can change the analyser to any of the out-of-box analysers by setting a anlyzer field. We demonstrate this below for testing a text with an English analyzer:

```
POST _analyze
{
  "text": "The movie was sick!!! Hilarious :) :) and WITTY ;) a KiLLer 👍",
  "analyzer": "english"
}
```
The response from the English analyser is: `movi,sick,hilari, witti, killer, 👍`
The stemmed words like `movi`, `hilari`, `witti` are not real words, but the incorrect spellings don’t matter as long as all the derived forms can match the stemmed words.

## Sorting 
Index the following four documents:
```
POST students/_doc/1
{
  "name":"John",
  "age":32
}
POST students/_doc/2
{
  "name":"Jane",
  "age":23
}

POST students/_doc/3
{
  "name":"Jon",
  "age":13
}

POST students/_doc/4
{
  "name":"Ron",
  "age":21
}
```

Note that `age` field is properly typed to a numerical data type (`long` as we are using dynamic mapping).

As age is a number, we can sort the data:
```
POST students/_search
{
  "sort": [
    {
      "age": {
        "order": "asc"
      }
    }
  ]
}
```

This code will sort all the students in an ascending order based on their ages:
```
"hits" : [
      {
        ...
        "_source" : {
          "name" : "Jon",
          "age" : 13
        },
        "sort" : [13]
      },
      {
        ...
        "_source" : {
          "name" : "Ron",
          "age" : 21
        },
        "sort" : [21]
      },
      {
        ...
        "_source" : {
          "name" : "Jane",
          "age" : 23
        },
        "sort" : [23]
      },
      {
        ...
        "_source" : {
          "name" : "John",
          "age" : 32
        },
        "sort" : [32]
      }
    ]
```
As you can see in the response, the students were ranked in ascending order.

## Limitations of schema-less feature
Let’s modify our student document and add another field: student’s `age` field which, though sounds like a number, we index it as a `text` field: 
````
PUT students_temp/_doc/1 #A This is the first document 
{
  "name":"John",
  "age":"12" # B The age variable’s value set as a string (in quotes) rather than a number
}
PUT students_temp/_doc/2 #C This is the second document 
{
  "name":"William",
  "age":"14" # D The age variable’s value set as a string (in quotes) rather than a number
}

```
The age field will be indexed as `text` rather than a number. Sorting the age will thrown an error:
```
GET students_temp/_search
{
  "sort": [
    {
      "age": {
        "order": "asc"
      }
    }
  ]
}
```
This throws an Error:
```
"root_cause" : [{
        "type" : "illegal_argument_exception",
        "reason" : "Text fields are not optimised for operations that require per-document field data like aggregations and sorting, so these operations are disabled by default. Please use a keyword field instead. Alternatively, set fielddata=true on [age] in order to load field data by uninverting the inverted index. Note that this can use significant memory."
      }]
...
```
Fortunately, Elasticsearch creates a second type (`keyword`) for every type by default. So, in order to get the sorting on the age field, we tweak the query: all we need to do is change the field name from `age` to `age.keyword`
```
GET students_temp/_search
{
  "sort": [
    {
      "*age.keyword*": {
        "order": "asc"
      }
    }
  ]
}
```

## Data Types

### IP Data types
Create a mapping with one field - set the field to `ip` data type:
```
PUT networks
{
  "mappings": {
    "properties": {
      "router_ip":{
        "type": "ip"
      }
    }
  }
}
```
Index a document with the IP address:
```
PUT networks/_doc/1
{
  "router_ip":"35.177.57.111"
}
```
Search for the matching IP addresses:

```
GET networks/_search
{
  "query":{
    "term": {
      "router_ip": {
        "value": "35.177.0.0/16"
      }
    }
  }
}
```

### Integer Range (`integer_range`) data type

Create an index (`vaccine_centre`) with `ages` field as `integer_range` data type
```
PUT vaccine_centre
{
  "mappings": {
    "properties": {
      "centre":{
        "type":"text"
      },
      "ages":{
        "type":"integer_range"
      }    
    }
  }
}
```
Index couple of documents:
```
PUT vaccine_centre/_doc/1
{
  "center":"St John's Primary",
  "ages":{
    "lte":"65",
    "gt":"50"
  }
}

PUT vaccine_centre/_doc/2
{
  "center":"Parish Centre",
  "ages":{
    "lte":"50",
    "gt":"35"
  }
}
```
Now let's search for a vaccine centre for a people of 65 year olds:
```
GET vaccine_centre/_search
{
  "query": {
    "match": {
      "ages": "65"
    }
  }
}
// Response:
"_source" : {
  "center" : "St John's Primary",
    "ages" : {
      "lte" : "65",
      "gt" : "50"
     }
}
```