<h3>Nginx的信号控制：</h3>
TERM, INT     直接杀死进程（粗暴）<br>
QUIT          优雅的关闭进程,即等请求结束后再关闭<br>
HUP           改变配置文件,平滑的重读配置文件   相当于 nginx -s reload  <br>  
USR1          重读日志,在日志按月/日分割时有用<br>
USR2          平滑的升级,不需重启nginx，升级nginx版本<br>
WINCH         优雅关闭旧的进程(配合USR2来进行升级)<br>
<br>
<h3>具体语法:</h3>
Kill -信号选项 nginx的主进程号<br>
Kill -HUP 4873 <br>
Kill -信号控制 `cat /xxx/path/log/nginx.pid`<br>
Kil; -USR1 `cat /xxx/path/log/nginx.pid`<br>