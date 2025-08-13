# ubuntu 时区文件
 - openwrt的docker，新建容器时，有些容易在环境变量中指定时区，会无效，直接挂载该文件到容器，可以解决时区问题
 - `/mnt/data/timezone/Shanghai:/etc/localtime:ro`