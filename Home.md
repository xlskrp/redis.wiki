# redis 구축

<pre><code>## https://redis.io/download/#redis-downloads 사이트에서 직접 다운로드 받아도 됨
wget http://download.redis.io/redis-stable.tar.gz
tar xvzf redis-stable.tar.gz
cd redis-stable
make
sudo make install



mkdir conf data pid logs

ln -s src/redis-server  ./
ln -s src/redis-cli  ./

nohup ./redis-server /module/redis-stable/conf/redis_6379.conf --bind 0.0.0.0 --port 6379 --pidfile /module/redis-stable/pid/redis_6379.pid --dir /module/redis-stable/data --logfile /module/redis-stable/logs/redis_6379.log --loglevel notice --appendfilename append_6379.aof --maxmemory "0" &


</code></pre>