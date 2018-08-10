## configuration example
```yaml
provider: agent
servers:
  server-1:
    key:  key1
    tags:
      - project1

  server-2:
    key: key2
    tags:
      - project2

  server-3:
    key: key
    tags:
      - project1
```
for a detailed overview of configuration: [[Configuration|Configuration]]

## query language:

### definition:
```
 ID -> [a-zA-z0-9-] (alphanumeric)
 TAG -> ID | ID+TAG
 EXP -> * | TAG | !TAG
 QUERY -> EXP | EXP,QUERY  

------------------------------
Special Chars:
, -> Separator
! -> Negation
+ -> And
* -> All
```


### explanation:
its a coma based language, based on the tags.
you deploy based on tags, you can use ! to negate a tag and a special case for * to deploy everything.
you can also use + as a logical "and", making valid queries such as "project+server" or "*,!project+server".
when you parse the configuration each server gets automatilly asigned its name as tag.

some examples:

`project1` should deploy **server-1 and server-3**   
`server-3` should deploy only **server-3**  
`project1,!server-3` should deploy **tags with project1 but excluding server-3**   

the query language should respect left-to-right for priorities  
something like:

`*,!abc`

would deploy **everything but servers with tag abc**  

something like:

`!abc,*`

would deploy **everything** ignoring previous exclude tag.