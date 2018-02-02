## Long term Architecture:



## Deployment Architecture:

  - Unix machine 
  - spring boot (jvm instance) 
  - ehcache (caching layer)  
  - block storage or local hierarchical file system storage url path for local storage to simulate disk



## Characteristics of the system (Assumptions made)
- Write heavy system
- Security concerns
- Data size is heterogeneous
- Ability to support multiple platforms

 
 
- though of using a message queue but figured since the number of writes are fewer than a big data system  just use strong hashing algorithm and go to the same machine using a layer 7 router to hash. 
- use a master slave concept to replicate disk which goes to disk.


Security


MD5 hash


Consistent Hashing


Restful design



CI and functional/unit test


Google ConcurrentLinkedHashMap Talk a bit about it





