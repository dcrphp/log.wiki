下面的说明文档注意版本  
安装方式:https://docs.graylog.org/en/3.3/pages/installation.html  
配置方式:https://docs.graylog.org/en/3.3/pages/configuration.html  
日志发送:https://docs.graylog.org/en/3.3/pages/sending_data.html  
警报配置:https://docs.graylog.org/en/3.3/pages/alerts.html  

配置里要注意的几个点是:  
1、elasticsearch_hosts  
2、password_secret  
3、root_password_sha2  
4、mongodb_uri  
5、http_bind_address:允许访问的地址  
6、http_publish_uri:如果不指定这个ip，则资源地址会使用系统IP  

