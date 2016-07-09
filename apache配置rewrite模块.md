## 阿里云apache配置
### 文件路径
`/alidata/server/httpd/conf/httpd.conf`

或者原始的：

`/alidata/server/httpd-2.2.27/conf/httpd.conf(2.2.27为版本号)`

### 开启rewrite模块
> 取消注释：LoadModule rewrite_module modules/mod_rewrite.so

### apache重启方式
> $service httpd restart

***

## linux-mint的apache2配置
### host路径
`/etc/hosts`

### 文件路径
原始配置文件

`/etc/apache2/apache2.conf` （就是httpd.conf）

虚拟主机配置文件

`/etc/apache2/sites-enabled/000-default.conf`

### 开启rewrite模块
> $ln -s /etc/apache2/mods-available/rewrite.load /etc/apache2/mods-enabled/rewrite.load

### 允许目录
AllowOverride All

### apache2重启方式
> $/etc/init.d/apache2 restart

## .htaccess文件的写法
> &lt;IfModule mod_rewrite.c&gt; <br />
> RewriteEngine On <br />
> RewriteCond %{REQUEST_FILENAME} !-d <br />
> RewriteCond %{REQUEST_FILENAME} !-f <br />
> RewriteRule ^(.*)$ index.php/$1 [QSA,PT,L] <br />
> &lt;/IfModule&gt; <br />