#### 查看nginx的信息

```shell
brew info nginx-full
```

#### 位置

```text
/opt/homebrew/etc/nginx/
```

#### 重新加载配置文件

```shell
nginx -s reload
```

重新加载日志:

```shell
nginx -s reopen
```

停止 nginx:

```shell
nginx -s stop
```

有序退出 nginx:

```shell
nginx -s quit
```

4.重启nginx

```shell
nginx -s reload
```

安装 ngnix

```shell
brew tap denji/homebrew-nginx
```

安装rtmp-module

```shell
brew install nginx-full --with-rtmp-module
```

#### 卸载nginx-full

```shell
brew uninstall nginx-full  
```

</br>
安装nginx-full

```shell
 brew install nginx-full --with-rtmp-module  
```
