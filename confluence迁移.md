confluence 6.15.6

附件存储
附件存储:	文件系统:
/data/atlassian-confluence-6.15.6/confluence/attachments

备份路径/data/atlassian-confluence-6.15.6/confluence/backups

Confluence主目录	/data/atlassian-confluence-6.15.6/confluence

备份成功
在 /var/atlassian/application-data/confluence/temp/xmlexport-20200118-152238-1.zip成功创建备份。 此文件将在24小时后删除。

从主目录导入
如果导出文件很大，则需要从主目录导入。 将文件复制到 /var/atlassian/application-data/confluence/restore，然后从下方将其导入

/data/atlassian-confluence-6.15.6/confluence


[root@localhost ~]# cp mysql-connector-java-5.1.48.jar /data/atlassian-confluence-6.15.6/confluence/bin
[root@localhost ~]# cp atlassian-agent.jar /data/atlassian-confluence-6.15.6/confluence/
 systemctl restart mysqld
[root@localhost ~]# echo 'export CATALINA_OPTS="-javaagent:/data/atlassian-confluence-6.15.6/confluence/atlassian-agent.jar ${CATALINA_OPTS}"' >> /data/atlassian-confluence-6.15.6/bin/setenv.sh
[root@localhost ~]# /etc/init.d/confluence stop
[root@localhost ~]# /etc/init.d/confluence start


172.18.14.210的 
java -jar /opt/atlassian/confluence/atlassian-agent.jar -p com.metainf.confluence.plugin.pagetreeexporter.pagetree-word-exporter-plugin conf -m aaa@bbb.com -n my_name -o https://zhile.io -s BN73-2EOG-0NGX-VKW4

导入数据后的
java -jar /opt/atlassian/confluence/atlassian-agent.jar -p mohamicorp-render-markdown conf -m aaa@bbb.com -n my_name -o https://zhile.io -s BS4Q-AXW5-WHUN-0AEA



172.18.236.80的
java -jar /opt/atlassian/confluence/atlassian-agent.jar -p org.swift.confluence.markdown conf -m aaa@bbb.com -n my_name -o https://zhile.io -s BS4Q-AXW5-WHUN-0AEA



123@qwe@ASD

mysqldump -uroot -p --max_allowed_packet=1G -q \--single-transaction --master-data=2 --databases confluence > /mnt/confluence.sql
mysqldump -u root -p–hex-blob confluence confluence.sql

-javaagent:/opt/atlassian/jira/atlassian-agent.jar



mysqldump --max_allowed_packet=1G -uroot -p confluence /mnt/mysqldump-2016-05-24-18-32.sql



mysqldump --max_allowed_packet=1073741824 confluence > /data/confluence.sql





236.83

java -jar /opt/atlassian/jira/atlassian-agent.jar -p reopening-counter jira -m aaa@bbb.com -n my_name -o https://zhile.io -s BF3M-170H-A08J-A1NU


java -jar /opt/atlassian/jira/atlassian-agent.jar -p jira -m aaa@bbb.com -n my_name -o https://zhile.io -s BYE5-14IJ-PN6B-1QBD






