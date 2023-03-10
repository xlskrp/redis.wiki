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
<img src="https://user-images.githubusercontent.com/108176836/223927488-4fda2100-94f2-48ab-b9cb-e8b5d303c37a.png" width="800px" height="600px"></img><br/>



6380 (Slave)   
<img src="https://user-images.githubusercontent.com/108176836/223922479-8ca3ec0f-6abc-4693-9520-7e7741d293f1.png" width="600px" height="300px"></img><br/>
<img src="https://user-images.githubusercontent.com/108176836/223927740-a2d5a0e8-0eed-4c7e-b9a8-8b00719ac0d1.png" width="800px" height="600px"></img><br/>

Master-Slave 데이터 연동 확인   
<img src="https://user-images.githubusercontent.com/108176836/223930280-911316d9-faf9-40ac-95ce-5781d88f604e.png" width="500px" height="300px"></img><br/>


Master 장애 발생 시   
<img src="https://user-images.githubusercontent.com/108176836/223930846-5818fa99-2f48-40cd-beca-056c07c8eb13.png" width="600px" height="100px"></img><br/>
<img src="https://user-images.githubusercontent.com/108176836/223930922-7003c802-a97f-4e81-ba41-b70156eaa9af.png" width="600px" height="100px"></img><br/>
<img src="https://user-images.githubusercontent.com/108176836/223931763-b8246ed7-a65b-44ed-9f41-8bcb7239fbb4.png" width="500px" height="300px"></img><br/>

<img src="https://user-images.githubusercontent.com/108176836/223932442-23894e37-ab04-4a55-bb22-e7d5f6254c4a.png" width="600px" height="100px"></img><br/>
<img src="https://user-images.githubusercontent.com/108176836/223932661-060d4548-c411-4c28-b584-2f54311e1369.png" width="800px" height="600px"></img><br/>
<img src="https://user-images.githubusercontent.com/108176836/223932889-5b6a0d18-513c-4570-ba40-eaf1bd6ae4c2.png" width="800px" height="600px"></img><br/>


Slave 승격   
<img src="https://user-images.githubusercontent.com/108176836/223935012-5800dffb-f9e5-41be-97b7-41e82024ac2a.png" width="600px" height="300px"></img><br/>
<img src="https://user-images.githubusercontent.com/108176836/223935810-165754ad-1fe9-4918-8d2c-8811dd58ad43.png" width="600px" height="300px"></img><br/>
<img src="https://user-images.githubusercontent.com/108176836/223936373-6169bd31-cb91-41d5-ab74-2332af0a3267.png" width="1300px" height="200px"></img><br/>   

<img src="https://user-images.githubusercontent.com/108176836/223939242-16fd9abe-64bb-4024-a2c9-7273428cb9d9.png" width="600px" height="300px"></img><br/>
<img src="https://user-images.githubusercontent.com/108176836/223939450-650039ba-607d-42e9-a06f-9f2c62a64860.png" width="600px" height="300px"></img><br/>
<img src="https://user-images.githubusercontent.com/108176836/223940065-ab8c3d08-4141-4f70-a92a-1fce176002da.png" width="600px" height="400px"></img><br/>
<img src="https://user-images.githubusercontent.com/108176836/223940432-e5e8c264-4983-4774-8f7b-68d8a7e1b05f.png" width="800px" height="600px"></img><br/>
<img src="https://user-images.githubusercontent.com/108176836/223940859-d3227ffd-1292-4518-a6b4-942fe6139cfd.png" width="1000px" height="600px"></img><br/>

<img src="https://user-images.githubusercontent.com/108176836/223941814-c5c700aa-c212-4b36-958d-8ce46d5cc5d4.png" width="600px" height="300px"></img><br/>


참고
====
* https://www.happykoo.net/@happykoo/posts/51
* https://velog.io/@limsubin/series/Redis-%EC%9A%B4%EC%98%81
* http://egloos.zum.com/sweeper/v/3157556
