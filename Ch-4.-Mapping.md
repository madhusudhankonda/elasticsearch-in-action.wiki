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