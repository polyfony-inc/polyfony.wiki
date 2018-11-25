If you get the error `The requested PHP extension ext-msgpack * is missing from your system.` 

First try installing msgpack this way : 

`apt install php-msgpack && service php7.2-fpm restart`

If that doesn't cut it : 

`apt install php7.2-dev` 

`cd /tmp/` 

`git clone https://github.com/msgpack/msgpack-php.git` 

`cd msgpack` 

`phpize` 

`make` 

`make install` 

`cp modules/msgpack.so /etc/php/7.2/modules/` 

`echo 'extension="msgpack.so"' > /etc/php/7.2/mods-available/msgpack.ini` 

`service php7.2-fpm restart` 

replace 7.2 with the current version on your system.