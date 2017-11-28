# installtion
dockerfile install
```
from centos:6.8
RUN yum install  -y readline-devel pcre-devel openssl-devel gcc wget lua-devel git gcc gcc-c++  make gmake vim unzip
RUN cd /opt && wget ftp://ftp.csx.cam.ac.uk/pub/software/programming/pcre/pcre-8.41.tar.gz && tar zxvf pcre-8.41.tar.gz 
#https://www.kyne.com.au/~mark/software/lua-cjson-manual.html#_installation 
#cjson安装手册
RUN cd /opt && wget https://www.kyne.com.au/~mark/software/download/lua-cjson-2.1.0.tar.gz && tar zxvf lua-cjson-2.1.0.tar.gz && cd lua-cjson-2.1.0 && sed -i 's/\/usr\/local/\/usr\/share\/lua\/5.1/g' Makefile
RUN cd /opt && wget https://openresty.org/download/openresty-1.11.2.5.tar.gz &&  tar zxvf openresty-1.11.2.5.tar.gz &&  cd openresty-1.11.2.5 && ./configure    --prefix=/opt/server/  --with-pcre=/opt/pcre-8.41  --with-pcre-jit && make && make install 
RUN mkdir /data/ && mkdir /data/waf && chmod 777 /data/waf
RUN ln -s /opt/server/nginx/sbin/nginx /usr/local/sbin/nginx
RUN cd /opt/ && wget http://luarocks.github.io/luarocks/releases/luarocks-2.4.3.tar.gz && tar zxvf luarocks-2.4.3.tar.gz && cd luarocks-2.4.3 && ./configure && make build && make install 
RUN luarocks install luafilesystem
```


