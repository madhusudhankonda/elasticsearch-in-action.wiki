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