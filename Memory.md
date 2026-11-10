

| Aspect           | Disk-based database              | In-memory cache                    |
|------------------|----------------------------------|------------------------------------|
| Storage          | SSD/HDD                          | RAM                                |
| Speed            | Relatively slower                | Extremely fast                     |
| Persistence      | Data survives restarts           | Usually temporary; may be lost     |
| Capacity         | Large and relatively cheap       | Smaller and more expensive         |
| Primary purpose  | Store authoritative data         | Speed up frequent access           |
| Typical use      | Transactions, queries, storage   | Fast key-value reads/writes        |
| Examples         | PostgreSQL, MySQL, MongoDB       | Redis, Memcached                   |
