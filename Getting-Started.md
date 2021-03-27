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

## Term level queries
```JSON
GET books/_search
{
  "_source": ["title","edition"], 
  "query": {
    "term": {
      "edition": {
        "value": 1
      }
    }
  }
}
// Response:
{
  "took" : 1,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 4,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "books",
        "_type" : "_doc",
        "_id" : "6",
        "_score" : 1.0,
        "_source" : {
          "edition" : 1,
          "title" : "Java Concurrency in Practice"
        }
      },
      {
        "_index" : "books",
        "_type" : "_doc",
        "_id" : "7",
        "_score" : 1.0,
        "_source" : {
          "edition" : 1,
          "title" : "Test-Driven: TDD and Acceptance TDD for Java Developers"
        }
      },
      {
        "_index" : "books",
        "_type" : "_doc",
        "_id" : "8",
        "_score" : 1.0,
        "_source" : {
          "edition" : 1,
          "title" : "Head First Object-Oriented Analysis Design"
        }
      },
      {
        "_index" : "books",
        "_type" : "_doc",
        "_id" : "9",
        "_score" : 1.0,
        "_source" : {
          "edition" : 1,
          "title" : "Java Performance: The Definite Guide"
        }
      }
    ]
  }
}
```
## Fuzzy Query to search with spelling errors
```JSON
GET books/_search
{
  "_source": false, 
  "query": {
    "fuzzy": {
      "title": {
        "value": "kava",
        "fuzziness": 1
      }
    }
  }
}
```
## Term Level Query to fetch first edition books
```JSON
GET books/_search
{
  "_source": ["title","edition"], 
  "query": {
    "term": {
      "edition": {
        "value": 1
      }
    }
  }
}
```
## Search for top-rated books
```JSON
GET books/_search
{
  "query": {
    "range": {
      "amazon_rating": {
        "gte": 4.5,
        "lte": 5
      }
    }
  }
}
```
## Bool query with all clauses
```JSON
GET books/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "author": "Joshua"
          }
        }
      ],
      "must_not": [
        {
          "range": {
            "amazon_rating": {
              "lte": 4.5
            }
          }
        }
      ],
      "filter": [
        {
          "range": {
            "release_date": {
              "gt": "2015-01-01"
            }
          }
        }
      ]
    }
  }
}
```

## Aggregations

Let's fetch the sum total of all critical patients across all countries in the dataset

```JSON
GET covid/_search
{
  "size": 0,
  "aggs": {
    "critical_patients": {
      "sum": {
        "field": "critical"
      }
    }
  }
}
// Response:
{
  "took" : 4,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 10,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "critical_patients" : {
      "value" : 44045.0
    }
  }
}
```

## Maximum metric
```JSON
GET covid/_search
{
  "size": 1, 
  "aggs": {
    "total_deaths": {
      "max": {
        "field": "deaths"
      }
    }
  }
}
// Response
{
  "took" : 1,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 10,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "total_deaths" : {
      "value" : 561142.0
    }
  }
}

```
## All Stats

```JSON
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "all_stats": {
      "stats": {
        "field": "deaths"
      }
    }
  }
}

//Response:
..
"aggregations" : {
    "all_stats" : {
      "count" : 10,
      "min" : 30772.0,
      "max" : 561142.0,
      "avg" : 163689.1,
      "sum" : 1636891.0
    }
  }
```

