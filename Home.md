## 一、安装前端面板

### 1、安装宝塔面板

安装要求：
内存：512M以上，推荐768M以上（纯面板约占系统60M内存）
硬盘：100M以上可用硬盘空间（纯面板约占20M磁盘空间）
系统：CentOS 7.1+ (Ubuntu16.04+.、Debian9.0+)，确保是干净的操作系统，没有安装过其它环境带的Apache/Nginx/php/MySQL（已有环境不可安装）

宝塔linux6.0版本是基于centos7开发的，务必使用centos7.x 系统
提示：Centos官方已宣布在2020年停止对Centos6的维护更新，各大软件开发商也逐渐停止对Centos6的兼容，新服务器不建议使用Centos6

访问这个地址根据需要安装：`https://www.bt.cn/bbs/thread-19376-1-1.html`

等待宝塔安装完毕后，根据自己需求安装PHP、MYSQL和Nginx等。

点击软件管理，找到php7.1设置，在禁用函数里面找一下proc开头的函数，找到后都删除。Debian环境下装了几次这两个函数都不在列表里面，Centos6系统安装宝塔后应该会有，如果实际操作删除成功就在php服务里面重启一下php。

然后在php7.1设置里面安装扩展fileinfo和redis

手动设置数据库，数据库名默认为ssrpanel 密码他会自己生成 可以自己设置 但是以后就不要轻易更改

接着把ssrpanel的数据库的权限设置为所有人

然后在站点设置里面添加如下伪静态：

`location / {`

`try_files $uri $uri/ /index.php$is_args$args;`

`}`

然后重启PHP

下载ssrpanel源码：

`cd /www/wwwroot/你添加的站点域名`

`git clone https://github.com/ssrpanel/ssrpanel.git tmp && mv tmp/.git . && rm -rf tmp && git reset --hard`

解下来就是导入数据

将db.sql导入到你设置的数据库

复制配置文件：

`cd /www/wwwroot/你添加的站点域名`

`cp .env.example .env`

修改.env中数据库相关配置

找到网站目录，把运行目录改为`/public`，保存

进入到ssrpanel目录：

`cd ssrpanel`

更新依赖

`php composer.phar update`

安装相关依赖：

`php composer.phar install`

生成站点key：

`php artisan key:generate`

将storage目录设为www用户组

`chown -R www:www storage/`

给storage目录设置777权限：

`chmod -R 777 storage/`

至此前端安装结束，打开浏览器访问域名(默认用户名密码是admin/123456)：

### 2、设置定时任务

根据历史教训，不建议使用宝塔的计划任务执行 SSRPanel 定时任务。

创建目录

宝塔：文件 – 目录

在 /home 下创建一个 www目录，并将其权限设置为 777  www 。

在 SSH 下执行命令：

`sudo -i`

`cd ~`

`crontab -e -u www`


粘贴并保存：

`* * * * * php /www/wwwroot/你的域名/artisan schedule:run >> /dev/null 2>&1`

（或者在宝塔面板-文件-var-spool-cron下面建立www文件，把上面代码复制进去也可以，权限为777  www）

查看运行状态

使用该命令查看运行日志：

`tail -f /var/log/cron`

SSRPanel 定时任务每分钟运行一次，请耐心等待。



### 新增：为邮件队列安装supervisor守护

`yum install python-setuptools`

`easy_install supervisor`

`echo_supervisord_conf > /etc/supervisord.conf`

`sed -i '$a [program:ssrpanel]\ncommand=php /www/wwwroot/ssrpanel/artisan queue:work database --queue=default --timeout=60 --sleep=5 --tries=3\nuser = root\nautostart = true\nautorestart = true' /etc/supervisord.conf`

`supervisord`

`echo "/usr/bin/supervisord -c /etc/supervisord.conf" >> /etc/rc.local`

`chmod +x /etc/rc.d/rc.local`

注意：里面的ssrpanel更换成你自己的名称和路径

## 二、安装后端节点

### 第一步：安装BBR

`wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh && chmod +x bbr.sh && ./bbr.sh`

等待重启完成之后输入：

`sysctl net.ipv4.tcp_congestion_control`

验证是否bbr已经生效，如果返回如下值，说明生效了，可以下一步。

`net.ipv4.tcp_congestion_control = bbr`

### 第二步：安装libsodium

依次一个一个输入如下命令：

`cd /root`

`apt-get install build-essential`，如果系统是CentOS，输入：`yum -y groupinstall "Development Tools"`

`wget https://github.com/jedisct1/libsodium/releases/download/1.0.15/libsodium-1.0.15.tar.gz`

`tar xf libsodium-1.0.15.tar.gz && cd libsodium-1.0.15`

`./configure && make -j2 && make install`

`echo /usr/local/lib > /etc/ld.so.conf.d/usr_local_lib.conf`

`ldconfig`

`第三步：安装shadowsocksr后端程序`

`cd /root`

`git clone -b manyuser https://github.com/shadowsocksrr/shadowsocksr.git`

`cd shadowsocksr`

`./setup_cymysql.sh`

`./initcfg.sh`

输入以下命令，修改userapiconfig.py的接口为`glzjinmod`，修改完毕按Ctrl+X，输入Y回车退出并保存

`nano userapiconfig.py`

输入以下命令，修改user-config.json，将connect_verbose_info的值改为`1`

`nano user-config.json`

输入以下命令，修改usermysql.json，将数据库信息改为前面自己创建的数据库信息，记得修改node_id的值为1，这个值是要和前端面板的节点ID相对应的

`nano usermysql.json`

回到宝塔面板，在安全里面放行3306数据库端口和10000后面ssrpanel需要用到的端口，这里设置放行10000至10500的端口

返回shell运行下面命令测试后端看是否正常，出现如下信息说明数据库连接正常

`python server.py`

运行正常后可以按Ctrl+C退出，运行下面的命令放入后台运行，如果前后端在同一台服务器上的可以运行./logrun.sh，这样管理后台能看到日志分析：

`./run.sh`

运行说明, 有几种方式
`python server.py` 用于调错的
`./run.sh` 无日志后台运行
`./logrun.sh` 有日志后台运行
`./stop.sh` 停止运行
`./tail.sh` 在有日志后台运行的情况下显示运行信息

为了运行更可靠，可以用Supervisor守护进程启动ssr，先安装supervisor

`yum install python-setuptools`

`easy_install supervisor`

`echo_supervisord_conf > /etc/supervisord.conf`

`sed -i '$a [program:ssr]\ncommand = python /root/shadowsocksr/server.py\nuser = root\nautostart = true\nautorestart = true' /etc/supervisord.conf`

`supervisord`

`echo "/usr/bin/supervisord -c /etc/supervisord.conf" >> /etc/rc.local`

`chmod +x /etc/rc.d/rc.local`

## 三、更新代码

`进入到SSRPanel目录下`

`1.手动更新： git pull`

`2.强制更新： sh ./update.sh `

`如果你更改了本地文件，手动更新会提示错误需要合并代码（自己搞定），强制更新会直接覆盖你本地所有更改过的文件`

`如果更新完代码各种错误，请先执行一遍 php composer.phar install`

## 四、校时

`如果架构是“面板机-数据库机-多节点机”，请务必保持各个服务器之间的时间一致，否则会产生：节点的在线数不准确、最后使用时间异常、单端口多用户功能失效等。`

`推荐统一使用CST时间并安装校时服务：`

`vim /etc/sysconfig/clock 把值改为 Asia/Shanghai`

`cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime`

`重启一下服务器，然后：`

`yum install ntp`

`ntpdate cn.pool.ntp.org`

### 每日自动校时（crontab）

`0 0 * * * /usr/sbin/ntpdate cn.pool.ntp.org `

### 如果是linode、Vultr等VPS，注意关闭防火墙！

CentOS 7.0默认使用的是firewall作为防火墙

查看防火墙状态

`firewall-cmd --state`

停止firewall

`systemctl stop firewalld.service`

禁止firewall开机启动

`systemctl disable firewalld.service `