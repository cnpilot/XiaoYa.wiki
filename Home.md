安装fuse

> sudo apt-get install fuse 

或者

> sudo yum install fuse

安装alist
这里使用默认5244端口

> mkdir -p /mnt/user/appdata

> docker run -d --restart=always -v /mnt/user/appdata/alist:/opt/alist/data -p 5244:5244 -e PUID=0 -e PGID=0 -e UMASK=022 --name="alist" xhofe/alist

在alist完成115、阿里云盘的登录并记录管理员密码

安装rclone

进入docker完成挂载webdav，如果不知道如何设置的可以跟着视频操作

这里需要在宿主机创建好conf文件复制过去 不然docker无法启动

> mkdir /mnt/user/appdata/rclone

> cp  /root/.config/rclone/rclone.conf /mnt/user/appdata/rclone

这里使用了只读挂载，网盘挂载路径是/mnt/alist

> docker run -d   --restart=always --name=rclone --volume /mnt/user/appdata/rclone:/config/rclone --volume /mnt/alist:/data/mount:shared --device /dev/fuse --cap-add SYS_ADMIN --security-opt apparmor:unconfined rclone/rclone mount alist: /data/mount --allow-other --allow-non-empty --read-only --vfs-read-chunk-size=4M --buffer-size=32M 

如果要卸载重启

umount /mnt/alist

docker restart rclone

emby也要添加这个挂载点mnt/alist:/mnt/alist:shared

> docker run -itd --restart=always --name embyserver -p 8096:8096 -e TZ=Asia/Shanghai -e PUID=0 -e PGID=0 --add-host=api.themoviedb.org:13.224.161.90 --add-host=api.themoviedb.org:13.35.8.65 --add-host=api.themoviedb.org:13.35.8.93 --add-host=api.themoviedb.org:13.35.8.6 --add-host=api.themoviedb.org:13.35.8.54 --add-host=image.tmdb.org:138.199.37.230 --add-host=image.tmdb.org:108.138.246.49 --add-host=api.thetvdb.org:13.225.89.239 --add-host=api.thetvdb.org:192.241.234.54 --volume /mnt/alist:/mnt/alist:shared emby/embyserver

下载脚本并修改代码
没nano的可以用vim或者vi

wget https://gitee.com/sonata1/code-snippet/raw/master/%E6%9D%82%E4%B8%83%E6%9D%82%E5%85%AB/emby115/alist_emby_nginx.tar.gz

tar -xzvf alist_emby_nginx.tar.gz -C /mnt/user/appdata

nano /mnt/user/appdata/chronos-emby/scripts/emby115/emby115.py

修改emby_www 为外网访问路径 默认填 http://ip:8097

修改emby_loc为内网emby服务地址172.17.0.1是docker默认主机地址

如果映射到主机8096就不用动了

挂载字典填入本地挂载点和115挂载点

比如115网盘的/电影，挂载到了/mnt/115，填{'/mnt/115':'/电影',}

如果挂载点和示例一样是/mnt/alist就不用修改了

多挂载点依次填入

如果5001端口被占用或者emby服务器端口不是8096需要修改nginx配置文件

修改成对应端口即可

jellyfin需要生成一个api_key填入，emby不需要

EMBY/jellyfin直推115/阿里云网盘，兼容第三方播放器EMBY/jellyfin直推115/阿里云网盘，兼容第三方播放器

> docker run --restart=always --name=nginx-emby --hostname=nginx-emby -p 8097:80 --net=bridge -v /mnt/user/appdata/nginx-emby:/etc/nginx -v /tmp/dockernginx/cache:/tmp/dockernginx/cache -v /tmp/dockernginx/tmp:/tmp/dockernginx/tmp -d nginx

> docker run -itd -p 5001:5001 --name=chronos-emby --net=bridge --restart=always -v /mnt/user/appdata/chronos-emby:/chronos -e PIP_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple simsemand/chronos

修改完成后运行docker

之后用emby客户端登录新的地址即可

不知道为什么测试时jellyfin桌面客户端时好时坏，建议用jellyfin mpv播放 

jellyfin安卓客户端不要选web模式
