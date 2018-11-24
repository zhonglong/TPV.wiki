Xibo左侧控制面板，选择“异常报告”，打开调试前会检查环境是否通过所有CMS环境检查，此时一般会有ZeroMQ惊叹号提示。如下：

    ZeroMQ   ZeroMQ用于向XMR发送消息，允许与播放器进行推送通信 

phpStudy中默认没有安装ZeroMQ，需要自行手动安装。
整个安装过程基本参照如下两个链接，但phpStudy与链接中使用的Wamp/xampp略有差异：

    Installing zeromq on Windows 7 WAMP server
    https://superuser.com/questions/585291/installing-zeromq-on-windows-7-wamp-server
    Windows下PHP使用ZMQ
    https://phperzh.com/articles/3787

#### 安装步骤
1. 打开phpStudy，依次点击“其他选项菜单”-“查看phpinfo”，记住**PHP Version**，**Architecture**和**Thread Safety**这三个重要参数；
2. 打开 http://pecl.php.net/package/zmq ，根据上一步的参数下载对应的DLL压缩包；以我的电脑为例，使用**php-5.6.27-nts + Apache**（X86），则下载php_zmq-1.1.2-5.6-nts-vc11-x86.zip；
3. 解压上一步的压缩包，将libzmq.dll复制到phpStudy/PHPTutorial/php/**php-{版本}**目录，将php_zmq.dll复制到phpStudy/PHPTutorial/php/**php-{版本}**/ext目录；
4. 打开phpStudy，依次点击“其他选项菜单”-“打开配置文件”-“php-ini”，在extension=php_xsl.dll后添加一行：**extension=php_zmq.dll**；
4. 重启phpStudy；

### 打开调试
Xibo左侧控制面板，选择“异常报告”，按步骤打开和关闭调试，导出日志等操作。