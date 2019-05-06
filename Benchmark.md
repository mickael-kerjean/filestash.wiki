With Lenovo X270: basic corei5, 4 cores and 8GB of RAM

# Index page:
- 10 concurrent connection: `ab -k -c 10 -n 50000 http://127.0.0.1:8334/`:
```
Server Software:        
Server Hostname:        127.0.0.1
Server Port:            8334

Document Path:          /
Document Length:        11413 bytes

Concurrency Level:      10
Time taken for tests:   8.553 seconds
Complete requests:      50000
Failed requests:        0
Keep-Alive requests:    0
Total transferred:      581500000 bytes
HTML transferred:       570650000 bytes
Requests per second:    5845.90 [#/sec] (mean)
Time per request:       1.711 [ms] (mean)
Time per request:       0.171 [ms] (mean, across all concurrent requests)
Transfer rate:          66394.38 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.1      0       3
Processing:     0    2   1.2      1      29
Waiting:        0    1   0.9      1      23
Total:          0    2   1.2      1      29

Percentage of the requests served within a certain time (ms)
  50%      1
  66%      2
  75%      2
  80%      2
  90%      3
  95%      4
  98%      5
  99%      6
 100%     29 (longest request)
```
- 100 concurrent connection: `ab -k -c 100 -n 50000 http://127.0.0.1:8334/`:
```
Server Software:        
Server Hostname:        127.0.0.1
Server Port:            8334

Document Path:          /
Document Length:        11413 bytes

Concurrency Level:      100
Time taken for tests:   7.926 seconds
Complete requests:      50000
Failed requests:        0
Keep-Alive requests:    0
Total transferred:      581500000 bytes
HTML transferred:       570650000 bytes
Requests per second:    6308.11 [#/sec] (mean)
Time per request:       15.853 [ms] (mean)
Time per request:       0.159 [ms] (mean, across all concurrent requests)
Transfer rate:          71643.87 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    1   1.1      1      16
Processing:     0   15  10.2     13     112
Waiting:        0   10   7.9      8     109
Total:          0   16  10.2     14     112

Percentage of the requests served within a certain time (ms)
  50%     14
  66%     18
  75%     21
  80%     23
  90%     29
  95%     35
  98%     42
  99%     48
 100%    112 (longest request)
```
peak RAM: 55MB

- 1000 concurrent connection: `ab -k -c 1000 -n 50000 http://127.0.0.1:8334/`:
```
Server Software:        
Server Hostname:        127.0.0.1
Server Port:            8334

Document Path:          /
Document Length:        11413 bytes

Concurrency Level:      1000
Time taken for tests:   8.596 seconds
Complete requests:      50000
Failed requests:        0
Keep-Alive requests:    0
Total transferred:      581500000 bytes
HTML transferred:       570650000 bytes
Requests per second:    5816.75 [#/sec] (mean)
Time per request:       171.917 [ms] (mean)
Time per request:       0.172 [ms] (mean, across all concurrent requests)
Transfer rate:          66063.31 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0  104 367.3      1    3187
Processing:     0   49  53.2     35     527
Waiting:        0   38  51.5     22     527
Total:          0  153 384.8     38    3382

Percentage of the requests served within a certain time (ms)
  50%     38
  66%     55
  75%     72
  80%     86
  90%    194
  95%   1071
  98%   1243
  99%   1389
 100%   3382 (longest request)
```
peak RAM: 71MB

- 4000 concurrent connection: `ab -k -c 3000 -n 50000 http://127.0.0.1:8334/`:
```
Server Software:        
Server Hostname:        127.0.0.1
Server Port:            8334

Document Path:          /
Document Length:        11413 bytes

Concurrency Level:      4000
Time taken for tests:   14.842 seconds
Complete requests:      50000
Failed requests:        0
Keep-Alive requests:    0
Total transferred:      581500000 bytes
HTML transferred:       570650000 bytes
Requests per second:    3368.73 [#/sec] (mean)
Time per request:       1187.390 [ms] (mean)
Time per request:       0.297 [ms] (mean, across all concurrent requests)
Transfer rate:          38260.12 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0  421 888.9      2    7285
Processing:     0  162 439.8     71   13601
Waiting:        0  147 439.3     50   13601
Total:          0  584 1111.2    115   14627

Percentage of the requests served within a certain time (ms)
  50%    115
  66%    326
  75%   1060
  80%   1095
  90%   1300
  95%   2007
  98%   3776
  99%   4870
 100%  14627 (longest request)
```
peak RAM: 96MB


# API call to list file within a directory using openssh-server in the same machine:
```
ab -k -c 1000 -n 100000 -H "X-Requested-With: XmlHttpRequest" -H "Cookie: xxxxx" http://127.0.0.1:8334/api/files/ls?path=%2F
```
```
Server Software:        
Server Hostname:        127.0.0.1
Server Port:            8334

Document Path:          /api/files/ls?path=%2F
Document Length:        1344 bytes

Concurrency Level:      1000
Time taken for tests:   28.417 seconds
Complete requests:      100000
Failed requests:        0
Keep-Alive requests:    100000
Total transferred:      160800000 bytes
HTML transferred:       134400000 bytes
Requests per second:    3518.99 [#/sec] (mean)
Time per request:       284.172 [ms] (mean)
Time per request:       0.284 [ms] (mean, across all concurrent requests)
Transfer rate:          5525.91 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    1  22.8      0    1027
Processing:    20  283  40.7    281    1211
Waiting:        1  283  40.7    281    1211
Total:         20  284  47.0    281    1318

Percentage of the requests served within a certain time (ms)
  50%    281
  66%    291
  75%    298
  80%    303
  90%    316
  95%    330
  98%    351
  99%    365
 100%   1318 (longest request)
```
peak RAM: 108MB