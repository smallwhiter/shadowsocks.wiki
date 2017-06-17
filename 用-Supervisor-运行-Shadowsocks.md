
1. 安装supervisor

        apt-get update
    
        apt-get install python-pip python-m2crypto supervisor

2. 配置

        vim /etc/supervisor/conf.d/shadowsocks.conf
        [program:shadowsocks]
        command=ssserver -c /etc/shadowsocks.json
        autostart=true
        autorestart=true
        user=root
        log_stderr=true
        logfile=/var/log/shadowsocks.log

如果端口 > 1024，把上面的 user=root 改成 user=nobody。

3. 优化  

        vim /etc/default/supervisor    

    最后一行加入

        ulimit -n 51200

4. 启动shadowsocks

        service supervisor start
        supervisorctl reload

5. supervisor 自启动

        vi /etc/rc.local

    在exit0上面加上：

        service supervisord start
	#### 查看服务状态

	运行状态：

        supervisorctl status

	如果遇到问题，可以检查日志：

        supervisorctl tail -f shadowsocks stderr

	重启 shadowsocks ：

        supervisorctl restart shadowsocks

	更新 supervisor 配置 :

        supervisorctl update






