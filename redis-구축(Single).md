<pre><code>## https://redis.io/download/#redis-downloads 사이트에서 직접 다운로드 받아도 됨
$ wget http://download.redis.io/redis-stable.tar.gz
$ tar xvzf redis-stable.tar.gz
$ cd redis-stable
</code></pre>

<pre><code>## 컴파일
$ make
</code></pre>
<img src="https://user-images.githubusercontent.com/108176836/223629882-e9eea230-bb7d-480e-961a-faa5e16b2a83.png" width="800px" height="600px"></img><br/>


<pre><code>## redis 설치
$ sudo make install
</code></pre>
<img src="https://user-images.githubusercontent.com/108176836/223630554-170a5521-0eff-4eac-aa0c-dd59fff852a1.png" width="800px" height="250px"></img><br/>


<pre><code>## make 및 make install error 가 발생하는 경우 gcc 버전 확인해볼 것. (Redis 6.0.x 이상 부터는 gcc 4.9 이상이 필요)
## gcc 설치
$ yum install gcc

## gcc 업그레이드
$ gcc --version
$ sudo yum install centos-release-scl
$ sudo yum-config-manager --enable rhel-server-rhscl-7-rpms
$ sudo yum install devtoolset-8
$ scl enable devtoolset-8 bash
$ gcc --version
</code></pre>

<pre><code>## 관리하기 쉽도록 디렉토리 분리
$ mkdir conf data pid logs
$ ln -s src/redis-server  ./
$ ln -s src/redis-cli  ./

## redis 실행
$ nohup ./redis-server /module/redis-stable/conf/redis_6379.conf --bind 0.0.0.0 --port 6379 --pidfile /module/redis-stable/pid/redis_6379.pid --dir /module/redis-stable/data --logfile /module/redis-stable/logs/redis_6379.log --loglevel notice --appendfilename append_6379.aof --maxmemory "0" &
</code></pre>
<img src="https://user-images.githubusercontent.com/108176836/223631115-a7d20c0f-67ab-4ce3-a70e-4e349bb6a18c.png" width="800px" height="150px"></img><br/>
<img src="https://user-images.githubusercontent.com/108176836/223631228-16c87d76-cc13-421f-a489-8fcb48b043a3.png" width="800px" height="150px"></img><br/>




참고
====
* https://it-jinsu.tistory.com/4
* https://dgkim5360.tistory.com/entry/install-redis-for-linux-or-windows