# docker 

* 參考： [Ubuntu Linux 安裝 Docker 步驟與使用教學](https://blog.gtwang.org/virtualization/ubuntu-linux-install-docker-tutorial/)
* 書：Docker —— 從入門到實踐
    * https://philipzheng.gitbooks.io/docker_practice/

## 安裝

```
$ sudo apt-get install docker.io
$ service docker status
$ sudo usermod -aG docker <username> // 然後登出後再重新登入 （如果是系統管理員帳號就不用做）
$ docker version
$ docker search ubuntu
$ docker pull ubuntu
$ docker images
```

## 執行

```
$ docker run ubuntu /bin/echo 'Hello world'
$ docker run -i -t ubuntu
```


## 使用


```
$ docker run -t -i node/riscv /bin/bash
.. 進入 docker 操作 ...

$ docker ps -l    列出最新執行版
CONTAINER ID        IMAGE               COMMAND             CREATED              STATUS                     PORTS               NAMES
4a7f5447b4b5        node/riscv          "/bin/bash"         About a minute ago   Exited (0) 9 seconds ago                       naughty_kowalevski

$ docker ps -a   列出所有執行版
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                       PORTS               NAMES
4a7f5447b4b5        node/riscv          "/bin/bash"         2 minutes ago       Exited (0) 51 seconds ago                        naughty_kowalevski
dc2393700ec1        node:carbon         "/bin/bash"         8 minutes ago       Up 8 minutes                                     objective_edison
93850632e972        node:carbon         "/bin/bash"         8 minutes ago       Exited (0) 8 minutes ago                         romantic_leavitt
5414b1135fcf        ubuntu              "/bin/bash"         2 hours ago         Up 2 hours                                       jolly_hawking
857c3b164321        node:carbon         "/bin/bash"         12 months ago       Exited (0) 12 months ago                         zealous_mahavira
02847d7babe8        ubuntu:latest       "/bin/bash"         12 months ago       Exited (255) 12 months ago                       agitated_yonath


$ docker commit dc2393 node/riscv  將該執行儲存 ...
```
