<pre><code>## redis 구축(Single), redis 구축(Master, Slave) 에서 구축한 redis 사용
## redis 구축(Single) 에서 기동한 6379 Master, redis 구축(Master, Slave) 에서 기동한 6380 Slave, 새롭게 Sentinel 로써 26379 기동 
$ cd /module/redis-stable/
$ cp conf/redis_6379.conf conf/redis_6380.conf

## Slave 가 될 6380 에 마스터 IP port 지정
## replicaof MasterIP Masterport
$ vi conf/redis_6380.conf
replicaof 127.0.0.1 6379

## 6380 기동
$ nohup ./redis-server /module/redis-stable/conf/redis_6380.conf --bind 0.0.0.0 --port 6380 --pidfile /module/redis-stable/pid/redis_6380.pid --dir /module/redis-stable/data --logfile /module/redis-stable/logs/redis_6380.log --loglevel notice --appendfilename append_6380.aof --maxmemory "0" &

</code></pre>