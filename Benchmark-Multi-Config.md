
Filestash has very light requirement when it comes to hardware. We made some experiments using SFTP (using openssh server) and performed some benchmark using the apache benchmark tool for different type of queries:
- Static file: measure of the througput when requesting a static asset (eg: index.html)
- List file: measure of the throughput when requesting a folder content
- Transcode image: measure of the throughput when asking for a thumbnail

*32MB of RAM on 1 core:*
```
|----------------------+-------------+------------+-----------------|
| Level of concurrency | Static file | List files | Transcode image |
|----------------------+-------------+------------+-----------------|
|                    1 | 3000 req/s  | 1357 req/s | 284 req/s       |
|                    5 | 4120 req/s  | 2373 req/s | 364 req/s       |
|                   10 | 4135 req/s  | 2504 req/s | 374 req/s       |
|                   20 | 4316 req/s  | 2492 req/s | 394 req/s       |
|                   50 | 4207 req/s  | 2723 req/s | 344 req/s       |
|                  100 | 4146 req/s  | 2735 req/s | failed          |
|                  500 | 4156 req/s  | 1767 req/s | failed          |
|                 1000 | 4048 req/s  | failed     | failed          |
|----------------------+-------------+------------+-----------------|
```
*128MB of RAM on 2 cores:*
```
|----------------------+-------------+------------+-----------------|
| Level of concurrency | Static file | List files | Transcode image |
|----------------------+-------------+------------+-----------------|
|                    1 | 3101 req/s  | 1322 req/s | 290 req/s       |
|                    5 | 5288 req/s  | 2449 req/s | 432 req/s       |
|                   10 | 5639 req/s  | 2742 req/s | 458 req/s       |
|                   20 | 5858 req/s  | 3015 req/s | 488 req/s       |
|                   50 | 6152 req/s  | 3323 req/s | 554 req/s       |
|                  100 | 6235 req/s  | 3690 req/s | 566 req/s       |
|                  500 | 6117 req/s  | 4012 req/s | failed          |
|                 1000 | 6138 req/s  | 4126 req/s | failed          |
|----------------------+-------------+------------+-----------------|
```
*512MB of RAM on 4 cores:*
```
|----------------------+-------------+------------+-----------------|
| Level of concurrency | Static file | List files | Transcode image |
|----------------------+-------------+------------+-----------------|
|                    1 | 3069 req/s  | 1336 req/s | 280 req/s       |
|                    5 | 5664 req/s  | 2970 req/s | 412 req/s       |
|                   10 | 5833 req/s  | 3523 req/s | 453 req/s       |
|                   20 | 5936 req/s  | 3953 req/s | 478 req/s       |
|                   50 | 5860 req/s  | 4124 req/s | 508 req/s       |
|                  100 | 5564 req/s  | 3282 req/s | 536 req/s       |
|                  500 | 5863 req/s  | 3554 req/s | 545 req/s       |
|                 1000 | 5826 req/s  | 3481 req/s | 449 req/s       |
|----------------------+-------------+------------+-----------------|
```


<!--
```
docker run -ti --cpuset-cpus=0 --memory 32M --net=host -v /home/mickael/Documents/projects/go/src/github.com/mickael-kerjean/filestash/dist:/app/ --name debian_runner32 debian:stretch bash

docker run -ti --cpuset-cpus=0,1 --memory 128M --net=host -v /home/mickael/Documents/projects/go/src/github.com/mickael-kerjean/filestash/dist:/app/ --name debian_runner128 debian:stretch bash

docker run -ti --cpuset-cpus=0,1,2,3 --memory 512M --net=host -v /home/mickael/Documents/projects/go/src/github.com/mickael-kerjean/filestash/dist:/app/ --name debian_runner512 debian:stretch bash

```

```
ab -k -c 5 -n 1000 http://127.0.0.1:8334/

ab -k -c 80 -n 1000 -H "X-Requested-With: XmlHttpRequest" -H "Cookie: auth=xxx;" http://127.0.0.1:8334/api/files/ls?path=%2F

ab -k -c 80 -n 1000 -H "X-Requested-With: XmlHttpRequest" -H "Cookie: auth=xxx;" http://127.0.0.1:8334/api/files/cat?path=%2Fhome%2Fmickael%2FDesktop%2Fscreenshot_20190424_200826.png&thumbnail=true
```
-->
