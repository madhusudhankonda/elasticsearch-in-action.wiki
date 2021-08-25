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
## Counting all documents
Using the `_count` API to retrieve the number of documents available in the `books` index:
```
GET books/_count
```
This will return the number of books in the `books` index:
```
{
  "count" : 3,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  }
}
```
### Fetching the document by its ID
Given an ID, we can fetch the document by issuing a GET command:
```
GET books/_doc/1
```
This should return the document that we've had indexed earlier:
```
{
  "_index" : "books",
  "_type" : "_doc",
  "_id" : "1",
  "_version" : 2,
  "_seq_no" : 3,
  "_primary_term" : 1,
  "found" : true,
  "_source" : {
    "title" : "Effective Java",
    "author" : "Joshua Bloch",
    "release_date" : "2001-06-01",
    "amazon_rating" : 4.7,
    "best_seller" : true,
    "prices" : {
      "usd" : 9.95,
      "gbp" : 7.95,
      "eur" : 8.95
    }
  }
}
```
To fetch only the source and ignoring the metadata, issue the command: `GET books/_source/1`

### Fetching multiple documents
To fetch multiple documents using a set a given IDs, we use a `ids` query on a `_search` endpoint:
```
GET books/_search
{
  "query": {
    "ids": {
      "values": [1,2,3]
    }
  }
}
```
This will return all three documents if available.
### Retrieving all documents 
We can fetch all documents in one go from the books index using a generic _search: 
```
GET books/_search
```
This will return all the documents available in the `books` index. This is equivalent to a `match_all` search query.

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

## Indexing Multiple Documents using _bulk API
Execute the following script in Kiabana window (the data is also present in the [code/datasets/books-kibana-dataset.txt](https://github.com/madhusudhankonda/elasticsearch-in-action/blob/main/datasets/books-kibana-dataset.txt)

```
POST _bulk
{"index":{"_index":"books","_id":"1"}}
{"title": "Core Java Volume I – Fundamentals","author": "Cay S. Horstmann","edition": 11, "synopsis": "Java reference book that offers a detailed explanation of various features of Core Java, including exception handling, interfaces, and lambda expressions. Significant highlights of the book include simple language, conciseness, and detailed examples.","amazon_rating": 4.6,"release_date": "2018-08-27","tags": ["Programming Languages, Java Programming"]}
{"index":{"_index":"books","_id":"2"}}
{"title": "Effective Java","author": "Joshua Bloch", "edition": 3,"synopsis": "A must-have book for every Java programmer and Java aspirant, Effective Java makes up for an excellent complementary read with other Java books or learning material. The book offers 78 best practices to follow for making the code better.", "amazon_rating": 4.7, "release_date": "2017-12-27", "tags": ["Object Oriented Software Design"]}
{"index":{"_index":"books","_id":"3"}}
{"title": "Java: A Beginner’s Guide", "author": "Herbert Schildt","edition": 8,"synopsis": "One of the most comprehensive books for learning Java. The book offers several hands-on exercises as well as a quiz section at the end of every chapter to let the readers self-evaluate their learning.","amazon_rating": 4.2,"release_date": "2018-11-20","tags": ["Software Design & Engineering", "Internet & Web"]}
{"index":{"_index":"books","_id":"4"}}
{"title": "Java - The Complete Reference","author": "Herbert Schildt","edition": 11,"synopsis": "Convenient Java reference book examining essential portions of the Java API library, Java. The book is full of discussions and apt examples to better Java learning.","amazon_rating": 4.4,"release_date": "2019-03-19","tags": ["Software Design & Engineering", "Internet & Web", "Computer Programming Language & Tool"]}
{"index":{"_index":"books","_id":"5"}}
{"title": "Head First Java","author": "Kathy Sierra and Bert Bates","edition":2, "synopsis": "The most important selling points of Head First Java is its simplicity and super-effective real-life analogies that pertain to the Java programming concepts.","amazon_rating": 4.3,"release_date": "2005-02-18","tags": ["IT Certification Exams", "Object-Oriented Software Design","Design Pattern Programming"]}
{"index":{"_index":"books","_id":"6"}}
{"title": "Java Concurrency in Practice","author": "Brian Goetz with Tim Peierls, Joshua Bloch, Joseph Bowbeer, David Holmes, and Doug Lea","edition": 1,"synopsis": "Java Concurrency in Practice is one of the best Java programming books to develop a rich understanding of concurrency and multithreading.","amazon_rating": 4.3,"release_date": "2006-05-09","tags": ["Computer Science Books", "Programming Languages", "Java Programming"]}
{"index":{"_index":"books","_id":"7"}}
{"title": "Test-Driven: TDD and Acceptance TDD for Java Developers","author": "Lasse Koskela","edition": 1,"synopsis": "Test-Driven is an excellent book for learning how to write unique automation testing programs. It is a must-have book for those Java developers that prioritize code quality as well as have a knack for writing unit, integration, and automation tests.","amazon_rating": 4.1,"release_date": "2007-10-22","tags": ["Software Architecture", "Software Design & Engineering", "Java Programming"]}
{"index":{"_index":"books","_id":"8"}}
{"title": "Head First Object-Oriented Analysis Design","author": "Brett D. McLaughlin, Gary Pollice & David West","edition": 1,"synopsis": "Head First is one of the most beautiful finest book series ever written on Java programming language. Another gem in the series is the Head First Object-Oriented Analysis Design.","amazon_rating": 3.9,"release_date": "2014-04-29","tags": ["Introductory & Beginning Programming", "Object-Oriented Software Design", "Java Programming"]}
{"index":{"_index":"books","_id":"9"}}
{"title": "Java Performance: The Definite Guide","author": "Scott Oaks","edition": 1,"synopsis": "Garbage collection, JVM, and performance tuning are some of the most favorable aspects of the Java programming language. It educates readers about maximizing Java threading and synchronization performance features, improve Java-driven database application performance, tackle performance issues","amazon_rating": 4.1,"release_date": "2014-03-04","tags": ["Design Pattern Programming", "Object-Oriented Software Design", "Computer Programming Language & Tool"]}
{"index":{"_index":"books","_id":"10"}}
{"title": "Head First Design Patterns", "author": "Eric Freeman & Elisabeth Robson with Kathy Sierra & Bert Bates","edition": 10,"synopsis": "Head First Design Patterns is one of the leading books to build that particular understanding of the Java programming language." ,"amazon_rating": 4.5,"release_date": "2014-03-04","tags": ["Design Pattern Programming", "Object-Oriented Software Design eTextbooks", "Web Development & Design eTextbooks"]}
```
This will index 10 books into Elasticsearch.

## Matching a Word Across Multiple Fields
Execute the query to match "Java" across two fields - "title" and "synopsis"
```
GET books/_search
{
  "_source": {
    "includes": "title"
  },
  "query": {
    "multi_match": {
      "query": "Java",
      "fields": ["title","synopsis"]
    }
  }
}
```
The results will be something like this:
```
{
  ...
  "hits" : [{
    ...
    "_score" : 0.33537668,
    "_source" : { 
      "title" : "Effective Java”, 
      "synopsis":"A must-have book for every Java…”,
     ...
    },{
    ...
    "_score" : 0.30060259,
    "_source" : { 
      "title" : "Head First Java”,
      “synopsis":"The most important selling points of Head First Java”
      ...
      },
      
      ...
  }]

}
```
## Boosting Queries
```
GET books/_search
{
  "_source": {
    "includes": ["title","synopsis"]
  },
  "query": {
    "multi_match": {
      "query": "Java",
      "fields": ["title^3","synopsis"]
    }
  }
}
```
The results would be like the following (compare the `_score` attribute before and after)
```
{
  ...
  "hits" : [{
    ...
    "_score" : 1.0061301,
    "_source" : { 
      "title" : "Effective Java”, 
      "synopsis":"A must-have book for every Java…”,
     ...
    },{
    ...
    "_score" : 0.90180784,
    "_source" : { 
      "title" : "Head First Java”,
      “synopsis":"The most important selling points of Head First Java”
      ...
      },
      
      ...
  }]

}
```
When you compare the score, the result for Effective Java is  `0.33537668` before boosting but the score rose to `1.0061301` after boosting the title field.