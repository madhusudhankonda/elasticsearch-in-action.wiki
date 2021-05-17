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