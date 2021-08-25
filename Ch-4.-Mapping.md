# Mapping

## Indexing a document for first time
```
PUT movies/_doc/1
{
  "title":"Godfather",
  "rating":4.9,
  "release_year":"1972/08/01"
}
```
## Fixing the incorrect values
Adding `age` field with text values to the student document
```
PUT students_temp/_doc/1 
{
  "name":"John",
  "age":"12"
}
PUT students_temp/_doc/2 
{
  "name":"William",
  "age":"14" 
}
```
The sort query will result in error:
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
The response indicates the operation is not allowed as the `age` has been defined as a text field.
To fix this, sort on `age.keyword` as the following query demonstrates:
```
GET students_temp/_search
{
  "sort": [ 
    {
      "age.keyword": { 
        "order": "asc" 
      }
    }
  ]
}
```
## Update existing schema
```
PUT employees/_mapping
{
  "properties":{
    "joining_date":{ 
      "type":"date",
      "format":"dd-mm-yyyy"
    },
    "phone_number":{
      "type":"keyword"
    }
  }
}
```

## Updating an empty index
```
PUT departments/_mapping 
{
  "properties":{
    "name":{
      "type":"text"
    }
  }
}
```
## Reindexing
```
POST _reindex
{
  "source": {"index": "orders"},
  "dest": {"index": "orders_new"}
}
```
## Type coercison
```
PUT cars/_doc/1
{
  "make":"BMW",
  "model":"X3",
  "age":"23"
}
```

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
```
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

### The `token_count` data type
Let's create a tech_books index with a mapping schema declaring of `title` as `token_count` type
```
PUT tech_books
{
  "mappings": {
    "properties": {
      "title": {
        "type": "token_count",
        "analyzer": "standard"
      }
    }
  }
}
```
You can fetch the schema definition by issuing the following command:
```
GET tech_books/_mapping

// This returns
{
  "tech_books" : {
    "mappings" : {
      "properties" : {
        "title" : {
          "type" : "token_count",
          "analyzer" : "standard"
        }
      }
    }
  }
}
```
Now that we have the schema ready, let's index few documents:
```
PUT tech_books/_doc/1
{
  "title":"Elasticsearch in Action"
}

PUT tech_books/_doc/2
{
  "title":"Elasticsearch for Java Developers"
}

PUT tech_books/_doc/3
{
  "title":"Elastic Stack in Action"
}
```
After successfully indexing these documents, let's run a range search to fetch the books with titles having between greater than 3 words and 5 words:
```
GET tech_books/_search
{
  "query": {
   "range": {
     "title": {
       "gt": 3,
       "lt": 5
     }
   }
  }
}
// Returns Elasticsearch for Java Developers (4 tokens) and Elastic Stack in Action (4 tokens) but omits Elasticsearch in Action (3 tokens). 
```
You can also issue a term level query too which results same as the above (Elasticsearch in Action will be omitted)
```
GET tech_books/_search
{
  "query": {
    "term": {
      "title": {
        "value": 4
      }
    }
  }
}
```
We can also enable token_count as a multi-typed field by using multi fields facility:
```
PUT tech_books
{
  "mappings": {
    "properties": {
      "title": {#A The title field is defined as text data type
        "type": "text",
        "fields": { #B The title field is declared to have multiple data types
          "word_count": { #C The word_count is the additional field
            "type": "token_count", #D The type of word_count
            "analyzer": "standard"#E mandatory to provide the analyzer
          }
        }
      }
    }
  }
}
```
The term query with the above multi-field in place becomes:
```
GET tech_books/_search
{
  "query": {
    "term": {#A We are using a term query
     "title.word_count": {#B The name of the field follows a <outer_field>.<inner_field> pattern
        "value": 4
      }
    }
  }
}
```
## Keyword data type

Let's create a mapping definition for a faculty with email address (we declare the `email` as multifield with `text` and `keyword` types)
```
PUT faculty
{
  "mappings": {
    "properties": {
      "email": {
        "type": "text",
        "fields": {
          "raw": {
            "type": "keyword"
          }
        }
      }
    }
  }
}
```
We index a faculty document:
```
PUT faculty/_doc/1
{
  "email":"johndoe@johndoe.com"
}
```
Let's search on the email:
```
GET faculty/_search
{
  "query": {
    "term": {
      "email.raw": {
        "value": "johndoe@johndoe.com"
      }
    }
  }
}
```
The above query returns the document as expected - because the `email.raw` field matches with the email value.

If we search on `johndoe` or `johndoe.com`, the query fails because the `email.raw` field is a keyword type and hence wasn't tokenized during indexing.

However, if you search `johndoe` or `johndoe.com` on `email` field (which is a `text` type), the search returns positive results:
```
GET faculty/_search
{
  "query": {
    "match": {
      "email": "johndoe.com"
    }
  }
}
```
### The `constant_keyword` data type
The following code snippet demonstrates the mapping for census schema with a single property `country`, its data type as `constant_keyword`. The `country`'s value is by default set to `United Kingdom`
```
PUT census 
{
  "mappings": {
    "properties": {
      "country":{
        "type": "constant_keyword",
        "value":"United Kingdom"
      }
    }
  }
}
```
Now, index a document for `John Doe`. Note there is no country field in the document.  
```
PUT census/_doc/1
{
  "name":"John Doe"
}
```
Run a term-level search query, with criteria of searching on the country as the United Kingdom (Remember, there is no country field in the above document we indexed a moment back, but we are searching all UK residents:
```
GET census/_search
{
  "query": {
    "term": {
      "country": {
        "value": "United Kingdom"
      }
    }
  }
}
```
The result returns the `John Doe`'s document. 

### The `wildcard` data type
Index the mapping with a field mapped to wildcard:
```
PUT errors
{
  "mappings": {
    "properties": {
      "description":{
        "type": "wildcard"
      }
    }
  }
}
```
Index a sample document:
```
PUT errors/_doc/1
{
  "description":"Nullpointer exception caused by as object is null"
}
```
Write a search query to fetch the errors based on a wild card:
```
GET errors/_search
{
  "query": {
    "wildcard": {
      "description": {
        "value": "*obj*"
      }
    }
  }
}
```
This query will return the object without fail.
## Date data type
Create a mapping definition for a flight data - with one filed `departure_date_time` as `date` type:
```
PUT flights
{
  "mappings": {
    "properties": {
      "departure_date_time":{
        "type": "date"
      }
    }
  }
}
```
Index few documents:
```
# Flight at 5.30am
PUT flights/_doc/1
{
 "departure_date_time" :"2021-08-06T05:30:00"
}
# Flight at 5.40am
PUT flights/_doc/2
{
 "departure_date_time" :"2021-08-06T05:40:00"
}
```

Now, let's query the flights between 5 and 5.30am
```
GET flights/_search
{
  "query": {
    "range": {
      "departure_date_time": {
        "gte": "2021-08-06T05:00:00",
        "lte": "2021-08-06T05:30:00"
      }
    }
  }
}
```
The above query should return our flight (doc 1) leaving at 5.30am.
We can do sorting and other date math operations on date fields.
```
GET flights/_search
{
  "query": {
    "range": {
      "departure_date_time": {
        "gte": "2021-08-06T05:00:00",
        "lte": "2021-08-06T05:50:00"
      }
    }
  },
  "sort": [
    {
      "departure_date_time": {
        "order": "desc"
      }
    }
  ]
}
```
Create a mapping definition with 4 different date formats that `departure_date_time` can be indexed:
```
PUT flights2
{
  "mappings": {
    "properties": {
      "departure_date_time":{
        "type": "date",
        "format": "dd-MM-yyyy||dd/MM/yyyy||yyyy-MM-dd||yyyy/MM/dd"
      }
    }
  }
}
```
We index four documents successfully in four types of dates:
```
PUT flights2/_doc/1
{
 "departure_date_time" :"01/08/2021" 
}
PUT flights2/_doc/2
{
 "departure_date_time" :"01-08-2021" 
}
PUT flights2/_doc/3
{
 "departure_date_time" :"2021-08-01" 
}
PUT flights2/_doc/4
{
 "departure_date_time" :"2021/08/01" 
}
```
## Numeric types
```
PUT students_numeric_types
{
  "mappings": {
    "properties": {
      "age":{
        "type": "short"
      },
      "grade":{
        "type": "half_float"
      },
      "roll_number":{
        "type": "long"
      }
      
    }
    
  }
}
```
## Boolean Data Type
Create an index with a field indicating if the movie is a blockbuster:
```
PUT blockbusters
{
  "mappings": {
    "properties": {
       "blockbuster":{
        "type": "boolean"
      }
    }
  }
}
```
Index couple of movies - a blockbuster and a flop:
```
PUT blockbusters/_doc/1
{
  "title":"Avatar",
  "blockbuster":true
}

PUT blockbusters/_doc/2
{
  "title":"Mulan",
  "blockbuster":"false"
}
```
We can now issue a term query to fetch all the blockbusters:

```
GET blockbusters/_search
{
  "query": {
    "term": {
      "blockbuster": {
        "value": "true"
      }
    }
  }
}
```
This query will return the Avatar as the blockbuster movie.

## Range Data types
### Date Range
Create the mapping schema for `trainings` index:
```
PUT trainings
{
  "mappings": {
    "properties": {
      "name":{
        "type": "text"
      },
      "training_dates":{
        "type": "date_range"
      }
    }
  }
}
``` 
Index few documents with trainings across different dates:
```
PUT trainings/_doc/1
{
  "name":"Functional Programming in Java",
  "training_dates":{
    "gte":"2021-08-07",
    "lte":"2021-08-10"
  }
}
PUT trainings/_doc/2
{
  "name":"Programming Kotlin",
  "training_dates":{
    "gte":"2021-08-09",
    "lte":"2021-08-12"
  }
}

PUT trainings/_doc/3
{
  "name":"Reactive Programming",
  "training_dates":{
    "gte":"2021-08-17",
    "lte":"2021-08-20"
  }
}
```
Now, let's issue a search to find trainings between certain dates:
```
GET trainings/_search
{
  "query": {
    "range": {
      "training_dates": {
        "gt": "2021-08-10",
        "lt": "2021-08-12"
      }
    }
  }
}
```
The Result should be one document:
```
..
"hits" : [
      {
        "_index" : "trainings",
        "_type" : "_doc",
        "_id" : "2",
        "_score" : 1.0,
        "_source" : {
          "name" : "Programming Kotlin",
          "training_dates" : {
            "gte" : "2021-08-09",
            "lte" : "2021-08-12"
          }
        }
      }
    ]
..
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
## Advanced Data Types

### Geo Point (`geo_point`) data type
The restaurants index with a schema definition consisting of an address with type `geo_point`:
```
PUT restaurants
{
  "mappings": {
    "properties": {
      "name":{
        "type": "text"
      },
      "address":{
        "type": "geo_point"
      }
    }
  }
}
```

We index a restaurant with an address below (London):
```
PUT restaurants/_doc/1
{
  "name":"Sticky Fingers",
  "address":{
    "lon":"0.1278",
    "lat":"51.5074"
  }
  
}
```

Now that we have documents in our store, we can fetch nearby restaurants using a `geo_bounding_box` query. The query takes in the lower and upper bound of longitude and latitude pairs:
```
GET restaurants/_search
{
  "query": {
    "geo_bounding_box":{
      "address":{
        "top_left":{
          "lon":"0",
          "lat":"52"
        },
        "bottom_right":{
          "lon":"1",
          "lat":"50"
        }
      }
    }
  }
}
```
The query retrieves our Sticky Fingers restaurant

### Object data type
Let's first create the email schema definition:

```
PUT emails
{
  "mappings": {
    "properties": {
      "to":{
        "type": "text"
      },
      "subject":{
        "type": "text"
      },
      "attachments":{
        "properties": {
          "filename":{
            "type":"text"
          },
          "filetype":{
            "type":"text"
          }
        }
      }
    }
  }
}
```

Let's fetch the mapping that was created by the above command:
```
{
  "emails" : {
    "mappings" : {
      "properties" : {
        "attachments" : {
          "properties" : {
            "filename" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            },
            "filetype" : {
              "type" : "text",
              "fields" : {
                "keyword" : {
                  "type" : "keyword",
                  "ignore_above" : 256
                }
              }
            }
          }
        },
        "subject" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "to:" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        }
      }
    }
  }
}
```
While there are no surprises there, there's one thing that may have caught your attention. The `attachments` field doesn't have a type declared shown in the response, while all other fields are proving to have a type associated with them.

Now it's indexing time. Let's index a document into the `emails` index:
```
PUT emails/_doc/1
{
  "to:":"johndoe@johndoe.com",
  "subject":"Testing Object Type",
  "attachments":{
    "filename":"file1.txt",
    "filetype":"confidential"
  }
}
```
Finally, we need to run a search query to match the file name:
```
GET emails/_search
{
  "query": {
    "term": {
      "attachments.filename.keyword": "file1.txt"
    }
  },"highlight": {
    "fields": {"attachments.filename.keyword": {}}
  }
}
```
We created a term query on a keyword field. This query will run the one lone document we have in our index.

### Limitations of an Object type
There's one limitation of working with object types - when we index an array of objects, the relationship between these inner objects gets lost. Let's find this out by an example.

Index a document with multiple attachments (attachments are passed in as an array):
```
PUT emails/_doc/2
{
  "to:":"mrs.doe@johndoe.com",
  "subject":"Multi attachments test",
  "attachments":[{#Array of attachments
    "filename":"file2.txt",
    "filetype":"confidential"
  },{
    "filename":"file3.txt",
    "filetype":"private"
  }]
}
```
We execute a query searching for the combination of `file2.txt` with `private` file type. This combination doesn't exist so ideally, the results should be none. However, unfortunately, that is not the case. Let's check it in action. Search the combination using a `bool` query 
```
GET emails/_search
{
  "query": {
    "bool": {
      "must": [
        {"term": {
          "attachments.filename.keyword": "file2.txt"
        }},
        {"term": {
          "attachments.filetype.keyword": "private"
        }}
      ]
    }
  },"highlight": {
    "fields": {"attachments.filename.keyword": {}}
  }
}
```
This query, unfortunately, returns a positive result:
```
{
  ...
  "hits" : {
    "total" : {
      "value" : 1,
      "relation" : "eq"
    },
    "max_score" : 1.605183,
    "hits" : [
      {
        "_index" : "emails",
        "_type" : "_doc",
        "_id" : "2",
        "_score" : 1.605183,
        "_source" : {
          "to:" : "mrs.doe@johndoe.com",
          "subject" : "Multi attachments test",
          "attachments" : [
            {
              "filename" : "file2.txt",
              "filetype" : "confidential"
            },
            {
              "filename" : "file3.txt",
              "filetype" : "private"
            }
          ]
        },
        "highlight" : {
          "attachments.filename.keyword" : [
            "<em>file2.txt</em>"
          ]
        }
      }
    ]
  }
}
```
To fix this issue, we use a specialized data type derived from the `object` - called `nested` data type.
### Nested (`nested`) Data type
Let's create the `emails_nested` index with `attachments` as a `nested` type. It also consists of subfields: `filename` declared as `keyword` and `filetype` as `text` type.
```
PUT emails_nested
{
  "mappings": {
    "properties": {
      "attachments": {
        "type": "nested",
        "properties": {
          "filename": {
            "type": "keyword"
          },
          "filetype": {
            "type": "text"
          }
        }
      }
    }
  }
}
```
Index a sample document with couple of attachments:
```
PUT emails_nested/_doc/1
{
  "attachments" : [
    {
      "filename" : "file1.txt",
      "filetype" :  "confidential"
    },
    {
      "filename" : "file2.txt",
      "filetype" :  "private"
    }
  ]
}
```
Now that we have the `emails_nested` prepped up with one document, let's write a search query. The query should NOT find a document for the search criteria (the `filename` and `filetype` of `file1.txt` and `private` respectively don't exist):
```
GET emails_nested/_search
{
  "query": {
    "nested": {
      "path": "attachments",
      "query": {
        "bool": {
          "must": [
            { "match": { "attachments.filename": "file1.txt" }},
            { "match": { "attachments.filetype":  "private" }} 
          ]
        }
      }
    }
  }
}
```
### Flattened data type

Define a schema with couple for fields defined as `flattened` data types:
```
PUT consultations
{
  "mappings": {
    "properties": {
      "patient_name":{
        "type": "text"
      },
      "doctor_notes":{
        "type": "flattened"
      }
    }
  }
}
```
Insert a sample document:
```
PUT consultations/_doc/1
{
  "patient_name":"John Doe",
  "doctor_notes":{
    "temperature":103,
    "symptoms":["chills","fever","headache"],
    "history":"none",
    "medication":["Antibiotics","Paracetamol"]
  }
}
```

The patient_info and doctor_notes are `flattened` fields - meaning the values will be indexed as keywords. We can only run non-full-text queries such as term level queries on `flattened` fields. Let's create a query to fetch the document with a criteria:
```
GET consultations/_search
{
  "query": {
    "match": {
      "doctor_notes": "Paracetamol"
    }
  }
}
#OR patient having chills
GET consultations/_search
{
  "query": {
    "match": {
      "doctor_notes": "fever"
    }
  }
}
```
This will return the document as the criteria matched. Issue one more query, this time a bit more advanced query using `bool` queries:

```
GET consultations/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "doctor_notes": "headache"
          }
        },
        {
          "match": {
            "doctor_notes": "Antibiotics"
          }
        }
      ],
      "must_not": [
        {"term": {
          "doctor_notes": {
            "value": "diabetics"
          }
        }}
      ]
    }
  }
}
``` 
This will search for headaches and antibiotics but the patient shouldn’t be diabetic. The query returns John Doe as expected.
