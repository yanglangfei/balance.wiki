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








