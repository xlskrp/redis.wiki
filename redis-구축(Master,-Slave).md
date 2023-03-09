<pre><code>## redis 구축(Single) 에서 구축한 redis 사용
## redis 구축(Single) 에서 기동한 6379 를 Master , 6380 으로 새롭게 Slave 로 기동
$ cd /module/redis-stable/
$ cp conf/redis_6379.conf conf/redis_6380.conf

## Slave 가 될 6380 에 마스터 IP port 지정
## replicaof MasterIP Masterport
$ vi conf/redis_6380.conf
replicaof 127.0.0.1 6379

## 6380 기동
$ nohup ./redis-server /module/redis-stable/conf/redis_6380.conf --bind 0.0.0.0 --port 6380 --pidfile /module/redis-stable/pid/redis_6380.pid --dir /module/redis-stable/data --logfile /module/redis-stable/logs/redis_6380.log --loglevel notice --appendfilename append_6380.aof --maxmemory "0" &

</code></pre>

<img src="https://user-images.githubusercontent.com/108176836/223919798-67c4f6d3-4e7e-4bdf-a378-2f38cf2d70ac.png" width="600px" height="100px"></img><br/>

6379 (Master)   
<img src="https://user-images.githubusercontent.com/108176836/223921659-5e0d6f28-cc23-4f9d-9d02-4f429093c633.png" width="600px" height="300px"></img><br/>

6380 (Slave)   
<img src="https://user-images.githubusercontent.com/108176836/223922479-8ca3ec0f-6abc-4693-9520-7e7741d293f1.png" width="600px" height="300px"></img><br/>
