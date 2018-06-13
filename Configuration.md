## Schema:
### provider (optional, but would have to define provider on each server)
a global provider option, check check [[Providers|Providers]] for options.

### servers
root element list of servers  

### server
each server has the following attributes:
- "name" (its the yaml key, required): name of the service (should be unique) 
- host: the url for the application.
- provider: a valid provider name, it will override global provider. 
- key (required): uri for provider (should contain auth)
- tags: list of tags (name is automatically added to tags)  

### tag format
should not include symbols `*`, `!` or `,` as these are reserver for the [[query language|Query-Language]].

## Example:
```yaml
provider: webhook
servers:
  server-1:
    host: host1
    provider: webhook
    key: "user:passwd@host:port"
    tags:
      - project1

  server-2:
    host: host2
    provider: agent
    key: key2   
    tags:
      - project2

  server-3:
    host: host3
    key: "user3:password3@host:port"
```