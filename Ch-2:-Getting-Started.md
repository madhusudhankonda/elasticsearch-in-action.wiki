## Getting Started

## Book JSON Document
Book data represented as JSON document
```
{
  "title":"Effective Java",
  "author":"Joshua Bloch",
  "release_date":"2001-06-01",
  "amazon_rating":4.7,
  "best_seller":true,
  "prices": {
    "usd":9.95,
    "gbp":7.95,
    "eur":8.95
  }
}
```
## Indexing a document using cURL command:
```
curl -XPUT "http://localhost:9200/books/_doc/1" -H 'Content-Type: application/json' -d'
{
  "title":"Effective Java",  
  "author":"Joshua Bloch",  
  "release_date":"2001-06-01",  
  "amazon_rating":4.7,  
  "best_seller":true,  
  "prices": {    
    "usd":9.95,    
    "gbp":7.95,    
    "eur":8.95  
  }
}'
```
## Indexing the `book` document using Kibana tool
```
PUT books/_doc/1
{
  "title":"Effective Java",
  "author":"Joshua Bloch",
  "release_date":"2001-06-01",
  "amazon_rating":4.7,
  "best_seller":true,
  "prices": {
    "usd":9.95,
    "gbp":7.95,
    "eur":8.95
  }
}
```
The response to the above request would be:
```
{
  "_index" : "books",
  "_type" : "_doc",
  "_id" : "1",
  "_version" : 1,
  "result" : "created",
  "_shards" : {
    "total" : 2,
    "successful" : 1,
    "failed" : 0
  },
  "_seq_no" : 0,
  "_primary_term" : 1
}
```
## Index More Documents

Index a document with ID 2:
```
PUT books/_doc/2
{
  "title":"Core Java Volume I - Fundamentals",
  "author":"Cay S. Horstmann",
  "release_date":"2018-08-27",
  "amazon_rating":4.8,
  "best_seller":true,
  "prices": {
    "usd":19.95,
    "gbp":17.95,
    "eur":18.95
  }
}
```
Index another (third) document with ID 3:
```
PUT books/_doc/3
{
  "title":"Java: A Beginner’s Guide",
  "author":"Herbert Schildt",
  "release_date":"2018-11-20",
  "amazon_rating":4.2,
  "best_seller":true,
  "prices": {
    "usd":19.99,
    "gbp":19.99,
    "eur":19.99
  }
}
```

## Search a Book Written By a Specific Author
Develop a `match` query to fetch book(s) written by Joshua:

```
GET books/_search
{
  "query": {
    "match": {
      "author": "Joshua"
    }
  }
}
```
It would return one book written by Joshua:
```
...
"hits" : [
      {
        "_index" : "books",
        "_type" : "_doc",
        "_id" : "1",
        "_score" : 1.0417082,
        "_source" : {
          "title" : "Effective Java",
          "author" : "Joshua Bloch",
          ...
        }
      }
    ]
```
## Search with an Exact Title

```
GET books/_search
{
  "query": {
    "match": {
      "title": {
        "query": "Effective java",
        "operator": "and"
      }
    }
  }
}
```
You'd expect one book returned to you, with an exact title "Effective Java"
