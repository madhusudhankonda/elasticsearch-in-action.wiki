# Getting Started
## Book Documents
```JSON
PUT books/_doc/1 
{
  "title":"Effective Java",
  "author": "Joshua Bloch"
}

PUT books/_doc/2
{
  "title": "Core Java Volume I - Fundamentals",
  "author": "Cay S. Horstmann",
  "release_date": "2018-08-27",
  "synopsis": "Java reference book that offers a detailed explanation of various features of Core Java"
}

PUT books/_doc/3
{
  "title": "Java: A Beginner’s Guide", 
  "author": "Herbert Schildt",
  "edition": 11,
  "amazon_rating": 4.2 
}
```
Fetching all documents using search endpoint:

```JSON
// Request
GET books/_search

//Response:
{
  "took" : 172,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 3,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "books",
        "_type" : "_doc",
        "_id" : "1",
        "_score" : 1.0,
        "_source" : {
          "title" : "Effective Java",
          "author" : "Joshua Bloch"
        }
      },
      {
        "_index" : "books",
        "_type" : "_doc",
        "_id" : "2",
        "_score" : 1.0,
        "_source" : {
          "title" : "Core Java Volume I - Fundamentals",
          "author" : "Cay S. Horstmann",
          "release_date" : "2018-08-27",
          "synopsis" : "Java reference book that offers a detailed explanation of various features of Core Java"
        }
      },
      {
        "_index" : "books",
        "_type" : "_doc",
        "_id" : "3",
        "_score" : 1.0,
        "_source" : {
          "title" : "Java: A Beginner’s Guide",
          "author" : "Herbert Schildt",
          "edition" : 11,
          "amazon_rating" : 4.2
        }
      }
    ]
  }
}
```

## Search for books written by an Author
```JSON
// Request:
GET books/_search
{
  "query": {
    "match": {
      "author": "Joshua"
    }
  }
}
// Response:
{
  "took" : 23,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 1,
      "relation" : "eq"
    },
    "max_score" : 1.093527,
    "hits" : [
      {
        "_index" : "books",
        "_type" : "_doc",
        "_id" : "1",
        "_score" : 1.093527,
        "_source" : {
          "title" : "Effective Java",
          "author" : "Joshua Bloch"
        }
      }
    ]
  }
}

```
## Searching a title
```JSON
// Request
GET books/_search
{
  "query": {
    "match": {
      "title": "Effective Java"
    }
  }
}
// Result
// You are expected to get three books, unfortunately.
```
## Searching across multiple fields
```JSON
GET books/_search
{
  "query": {
    "multi_match": {
      "query": "Java",
      "fields": ["title","synopsis"]
    }
  }
}
```
