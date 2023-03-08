<pre><code>
## redis 구축(Single) 에서 구축한 redis 사용

Master 6379
Slave  6380

$ cd /module/redis-stable/
$ cp conf/redis_6379.conf conf/redis_6380.conf
$ vi conf/redis_6380.conf
replicaof 127.0.0.1 6379


$ nohup ./redis-server /module/redis-stable/conf/redis_6380.conf --bind 0.0.0.0 --port 6380 --pidfile /module/redis-stable/pid/redis_6380.pid --dir /module/redis-stable/data --logfile /module/redis-stable/logs/redis_6380.log --loglevel notice --appendfilename append_6380.aof --maxmemory "0" &

</code></pre>