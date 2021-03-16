1.首先，如图所示，使用yum软件包管理器安装最新版本的预构建OpenJDK 8软件包。

＃yum安装java-1.8.0-openjdk-devel
2.接下来，创建一个专用的airsonic用户，目录（存储媒体服务器文件），并使用以下命令将所有权分配给将运行Airsonic的用户。

＃useradd airsonic
＃mkdir / var / airsonic
＃mkdir / var / media_files
＃chown airsonic / var / airsonic
＃chown airsonic / var / media_files

3.现在，.war从下载页面下载最新的Airsonic 软件包，或使用以下wget命令获取它。

＃wget https://github.com/airsonic/airsonic/releases/download/v10.1.2/airsonic.war --output-document = / var / airsonic / airsonic.war
4.要使Airsonic与systemd一起使用，您需要在/ etc / systemd / system /目录下下载其单位文件，并重新加载systemd管理器配置以启动airsonic服务，使其在启动时启动，并检查其是否已启动。使用以下命令启动并运行。

＃wget https://raw.githubusercontent.com/airsonic/airsonic/master/contrib/airsonic.service -O /etc/systemd/system/airsonic.service
＃systemctl守护进程重新加载
＃systemctl启动airsonic.service
＃systemctl启用airsonic.service
＃systemctl状态airsonic.service
样本输出
● airsonic.service-Airsonic媒体服务器
   已加载：已加载（/etc/systemd/system/airsonic.service；已启用；供应商预设：已禁用）
   活动：自Tue 2018-09-04 04:17:12 EDT起活动（运行） ; 14s前
 主PID：12926（java）
   CGroup：/system.slice/airsonic.service
           └─12926/ usr / bin / java -Xmx700m -Dairsonic.home = / var / airsonic -Dserver.context-pa ...

Sep 04 04:17:12 tecmint.com systemd [1]：正在启动Airsonic Media Server ...
Sep 04 04:17:20 tecmint.com java [12926]：_ _
Sep 04 04:17:20 tecmint.com java [12926]：/ \（_）（_）
Sep 04 04:17:20 tecmint.com java [12926]：/ \ _ _ __ ___ ___ _ __ _ ___
Sep 04 04:17:20 tecmint.com java [12926]：/ / \ \ | | | '__ | / __ | / _ \ | '_ \ | | / __ |
Sep 04 04:17:20 tecmint.com java [12926]：/ ____ \ | | | \ __ \（_）| | | | | （__
Sep 04 04:17:20 tecmint.com java [12926]：/ _ / \ _ \ _ | _ || | ___ / \ ___ / | _ | | _ | _ | \ ___ |
Sep 04 04:17:20 tecmint.com java [12926]：10.1.2-RELEASE
Sep 04 04:17:21 tecmint.com java [12926]：2018-09-04 04：17：21.526信息--- org.airsonic .... /）
Sep 04 04:17:21 tecmint.com java [12926]：2018-09-04 04：17：21.573信息--- org.airsonic .... acy
提示：有些行被省略了，使用-l可以完整显示。
另外，您需要设置配置文件，可以在其中查看/修改任何启动设置，如下所示。请注意，每次对此文件进行任何更改时，都需要重新启动airsonic服务以应用更改。

＃wget https://raw.githubusercontent.com/airsonic/airsonic/master/contrib/airsonic-systemd-env -O / etc / sysconfig / airsonic
5.一切就绪后，您可以通过以下URL访问Airsonic，使用用户名和密码“ admin”登录，然后更改密码。

http：// localhost：8080 / airsonic
http：// IP地址：8080 / airsonic
http://domain.com:8080/airsonic
Airsonic登录
Airsonic登录
6.登录后，您将进入管理控制台，单击“ 更改管理员密码 ”，然后更改管理员帐户的默认密码以保护服务器。

AirSonic管理员密码
AirSonic管理员密码
7.接下来，设置媒体文件夹，Airsonic将在其中保存您的音乐和视频。转到设置> 媒体文件夹以添加文件夹。为了进行测试，我们使用/var/media_files了之前创建的内容。设置正确的目录后，单击保存。

AirSonic设置媒体文件夹
AirSonic设置媒体文件夹
注意：

Airsonic将根据您在磁盘上添加的媒体文件夹中的音乐组织方式来组织您的音乐。
建议您添加的音乐文件夹以“ 艺术家/专辑/歌曲 ”的方式组织。
您可以使用MediaMonkey之类的音乐管理器来组织音乐。
您还可以创建具有不同权限的新用户帐户，并通过Airsonic设置执行更多操作。有关更多信息，请阅读以下网站的Airsonic文档：https ://airsonic.github.io

就这样！Airsonic是一款简单的跨平台免费媒体服务器，可用于流式传输音乐和视频。如果您对本文有任何想法，请在下面的评论部分中与我们分享。