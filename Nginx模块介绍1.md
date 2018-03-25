查看安装模块

nginx -V

日志类型： error.log  access.log

根据 log_format 配置日志格式 / 配置在 location 节点中

Nginx变量

Http请求变量  arg_PARAMETER（请求参数）  http_HEADER (请求header中的信息) sent_http_HEADER (响应的header信息)

内置变量 Nginx 内置

自定义变量

Nginx 模块介绍

1 状态监控 stub_status 配置在 location节点下  直接访问该节点可以查看nginx状态信息

location /mystatus{

   stub_status;

}

nginx -tc /etc/nginx/nginx.conf

nginx -s reload -c /etc/nginx/nginx.conf

2  随机主页设置  random_index_module  配置在 location 节点

location / {

  #开启随机主页配置

  random_index on;

  #随机主页的文件路径 

  root /opt/app/code;

}

3  替换字符模块  htt_sub_modul  配置在 http server  location 节点

location / {

  root /opt/code;
  
  index  index.html index.htm;

  sub_filter '旧的字符' '新的字符';

  sub_filter_once off;    #替换全部字符

}

4 连接频率限制  limit_conn_modul      请求限制  limit_req_modul

http {

  limit_conn_zone $binanry_remote_addr zone=myconnzone:1m;

  limit_req_zone $binanry_remote_addr zone=myreqzone:1m rate:1r/s;   #每秒每个IP请求一次



  location / {

   limit_conn myconnzone 1;  #同一时刻只允许一个IP连接

  limit_req zone=myreqzone burst=3  nodelay;  #延迟三个请求 其他请求不延迟
  
  limit_req zone=myreqzone burst=3;

  limit_req zone=myreqzone; 

 }

}

5  访问控制    基于IP http_access_modul   基于用户的信任登陆  http_auth_basic_modul

 










