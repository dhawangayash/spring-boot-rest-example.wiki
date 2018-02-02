

## Deployment Architecture
 spring boot - ehcache - unix machine - s3 url path for local storage to simulate disk

### Write heavy system
    System is a write heavy system 
     - though of using a message queue but figured since the number of writes are
    fewer than a big data system figured just use strong hashing algorithm and go to the same machine.
     - use a master slave concept to replicate disk.


problem statement
    Design a google keep like system.

Assumptions
    Write intensive system.
    Security is a concern


Security


MD5 hash


Consistent Hashing


Restful design



CI and functional/unit test


Google ConcurrentLinkedHashMap Talk a bit about it





