## Recap :
* for_each : creating multiple resources 
    * each.key
    * each.value
* set & map 
* Duplicated not allowed in set 
* map allow duplicates 

* dynamic - repetetive block(not for resource)
    * We will get special variables with the dynamic name we defined 
    * ingress.value.port 
    * ingress.value.protocol

## Data sources :
* Data sources help us in reading the esxisting information in AWS without creating & managing the resources .


```
data "<DATA_SOURCE_TYPE>" "<LOCAL_NAME>" {
  # Provider-specific query arguments
  <ARGUMENT_1> = "<VALUE>"

  # Optional nested filter blocks
  filter {
    name   = "<FILTER_NAME>"
    values = ["<FILTER_VALUE>"]
  }

}

```

## BUILT in functions :
* terraform predifined functions
* lookup 
* min
* max 
* merge 
* startswith
