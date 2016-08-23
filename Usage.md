### GUI generator
TL;DR

### Schema generator

Syntax
```shell
    field_1:option1(value):option2(value),
    field_2:option1(value):option2(value)
```
Example
```shell
   name:string(50):nullable,
   username:string(50):unique,
   status:boolean:default(true)
```
_Note_: fields separated by commas