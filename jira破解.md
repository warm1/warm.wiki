jira破解：

1.安装jdk8和、jira二进制文件和mysql5.7

2.创建jira数据库，uft8编码，下载破解插件atlassian-agent.jar

3.将atlassian-agent.jar添加JAVA_OPTS参数 -javaagent:/${PATH}/atlassian-agent.jar

4.启动jira,配置数据库信息，记录服务ID:xxxxxxxx

5.破解 java -jar /${PATH}/atlassian-agent.jar -p jira -m aaa@bbb.com -n my_name -o https://zhile.io -s  xxxxxx

记录破解后的liences,插件破解同类。

jira迁移：

1.逻辑备份数据，“管理” → “系统” → "系统备份"，将数据库的内容以逻辑方式备份

2.备份附件和用户头像，jira数据目录下attachments 和 avatars 打包

3.将1和2中的文件上传到目标服务器对应目录，修改attachments 和 avatars目录属主，“管理” → “系统” → "系统还原"，输入破解后的序列号

4.验证迁移后的数据正确性