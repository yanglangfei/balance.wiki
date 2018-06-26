下载nginx <br>
http://nginx.org/en/download.html<br>
安装 nginx <br>
window :直接解压到安装路径
<br><br>
启动 nginx<br>
1>、cd C:\Users\Administrator\Downloads\nginx-1.12.2<br>
2>、nginx<br>
<br>
修改配置文件  验证正确性<br>
1>、cd C:\Users\Administrator\Downloads\nginx-1.12.2<br>
2>、nginx -t<br>
<br>
重新加载配置<br>
nginx -s reload
<br>
https://blog.csdn.net/linfanhehe/article/details/51964868
<br>
Nginx 负载均衡显示的是Tomcat端口
 location / {  
         proxy_pass http://localhost:8080 ;  
           proxy_set_header Host $host:80;  
        proxy_set_header X-Real-IP $remote_addr;  
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;  
        proxy_set_header Via "nginx";  
        port_in_redirect off;  
        }  
