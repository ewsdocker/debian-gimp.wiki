## About Php 5.6  
The **Php** _5.6_ package is no longer available in the standard **Debian** _9.4_ library.  However, several independent packages are available.  

The package chosen to provide **Php** _5.6_ is from [**Deb.Sury.Org**](http://deb.sury.org), "a home for packaging various software into **Debian** and **Ubuntu**... [the] most notable package under **DEB.SURY.ORG** is the **PHP** packaging."  

The package downloaded from **deb.sury.org** includes **Php** versions _5.6_, _7.0_, _7.1_ and _7.2_, although **Php** _5.6_ is the only version used in this project.  There is a project on [GitHub](https://github.com/) to report errors/problems to the project at [oerdnj/deb.sury.org](https://github.com/oerdnj/deb.sury.org), and a Wiki detailing how to use the package at [oerdjn Wiki](https://github.com/oerdnj/deb.sury.org/wiki).
____  
## Installing the deb.sury.org Php 5.6 package  
The _apt package management_ direcotry is updated with the **deb.sury.org** repository:

    echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/php.list 
    wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg 
    apt-get -y update
____  
## Php 5.6 Modules  
The following **Php** _5.6_ module(s) are automatically loaded:  

    apt-get install php5.6      php5.6-apcu     php5.6-cgi    php5.6-cli \ 
                    php5.6-curl php5.6-fpm      php5.6-gd     php5.6-intl \ 
                    php5.6-json php5.6-mbstring php5.6-mcrypt php5.6-mysqlnd \
                    php5.6-phar php5.6-xml  

____  
## Additional Php Functionality  
**Php Composer**:  

    mkdir composer  
    cd composer  
    curl -sS https://getcomposer.org/installer | php && mv composer.phar /usr/local/bin/composer  

____  
[Quick Start&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-eclipse-php/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Eclipse for Php](https://github.com/ewsdocker/debian-eclipse-php/wiki/Eclipse)  