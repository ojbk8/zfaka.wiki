# 1.下载yaf代码
> YAF官方下载地址：http://pecl.php.net/package/yaf
<pre>
wget -c http://pecl.php.net/get/yaf-3.0.4.tgz
</pre>

# 2.解压
<pre>
tar zxf yaf-3.0.4.tgz
</pre>

# 3.安装
<pre>
cd yaf-3.0.4/ && phpize
./configure --with-php-config=/usr/local/php/bin/php-config
make && make install
</pre>

# 4.配置php.ini
<pre>
vi /usr/local/php/etc/php.ini
#添加如下内容：
extension=yaf.so
yaf.environ='product'
yaf.use_namespace=1
</pre>

# 5.重起php服务
<pre>
lnmp php-fpm restart
</pre>