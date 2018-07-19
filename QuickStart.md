## Quick Start

The information on this page has been tailored to get the **ewsdocker/debian-eclipse-php** container built as simply as possible.  

____  
### Downloading ewsdocker/debian-eclipse-php (optional)
Although downloading the **ewsdocer/debian-eclipse-php** docker _image_ to the local docker _host_ is not required (it will be loaded automatically on the first run), it can be useful to pre-load the docker _image_ so there is no waiting when the need for the docker _container_ arises.  

    docker pull ewsdocker/debian-eclipse-php

will download the **latest** version to the docker _host_.  The following command

    docker pull ewsdocker/debian-eclipse-php:1.1.3  

will download the **1.1.3** version of the docker _image_, and the command  
  
      docker pull ewsdocker/debian-eclipse-php:edge  
  
will download the **edge** version to the docker _host_.  

____  
### Installing the _Run_ script
The following command will install the **debian-eclipse-php.run** script into the designated **/userbin** folder on the docker host:

    docker run --rm \
               -v ${HOME}/.config/docker/eclipse/php:/root \
               -v ${HOME}/bin:/userbin \
           ewsdocker/debian-eclipse-php setup  


After the above command completes, the **run** script will be found in the user's **~/bin** directory.  

Starting with **version 1.1.3**, the Eclipse icon, **icon.xpm**, will be placed in the _${HOME}/.config/docker/eclipse/php_ folder on the docker _host_.  The icon can be used in a custom desktop definition file by pointing the icon entry to _${HOME}/.config/docker/eclipse/php/icon.xpm_.


Also, beginning with **version 1.1.6**, the **eclipse-php.desktop** file, compatable with the **LXDE** desktop, will be placed in the _${HOME}/.config/docker/eclipse/php_ folder.  The **eclipse-php.desktop** file should be copied from _${HOME}/.config/docker/eclipse/php_ to the docker host _/usr/share/applications_ folder before using it.

    sudo cp ${HOME}/.config/docker/eclipse/php/eclipse-php.desktop /usr/share/applications  
    sudo chmod 644 /usr/share/applications/eclipse-php.desktop  


____  
#### debian-eclipse-php.run  

Assuming that the following volume definition 

    -v v${HOME}/bin:/userbin  

as shown in the example above, the debian-eclipse-php.run script can be started with  

    ~/bin/debian-eclips-php.run

The script is a sample and should be modified for personal use.  Refer to the discussion below.

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/.config/docker/eclipse/php:/root \
               -v /media/dev-2018/git/ewsdocker:/project \
               -v /media/dev-2018:/source \
               -v /media/dev-2018/workspace:/workspace \
               --name=debian-eclipse-php \
           ewsdocker/debian-eclipse-php:latest  

____  
#### Mapping docker host resources to the docker container
The following is a list of exposed volumes and the intended use:
____  

<table>
  <tr>
    <td><b>/workspace</b></td>
    <td>
      Maps the <b>/workspace</b> directory on the docker <i>container</i> to the <b>workspace</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/workspace:/workspace</b>
      <br><br>
      will map the <b>/workspace</b> directory on the docker <i>container> to the user's <b>~/workspace</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  

<table>
  <tr>
    <td ><b>/userbin</b></td>
    <td>
      Maps the <b>/userbin</b> directory on the docker <i>container</i> to the <b>bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/bin:/userbin</b>
      <br><br>
      will map the <b>/userbin</b> directory on the docker <i>container> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  

<table>
  <tr>
    <td ><b>/library</b></td>
    <td>
      A user-defined directory that maps the <b>/library</b> directory on the docker <i>container</i> to a directory on the docker <i>host<i>.
      <br>
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v /usr/local/share/library:/library</b>
      <br><br>
      will map the <b>/library</b> directory on the docker <i>container</i> to the <b>/usr/local/share/library</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  

<table>
  <tr>
    <td ><b>/source</b></td>
    <td>
      A user-defined directory that maps the <b>/source</b> directory on the docker <i>container</i> to a directory on the docker <i>host</i>.<br>
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v /media/dev-2018/ewsdocker:/source</b>
      <br><br>
      will map the <b>/source</b> dirctory on the docker <i>container</i> to the <b>/media/dev-2018/ewsdocker</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  
### Persistence
In order to persist the Eclipse application state, a location on the docker _host_ must be provided to store the necessary information.  This can be accomplished with the following volume option in the run command:

    -v ${HOME}/.config/eclipse:/root  

Since the information is stored in the docker _container_ **/root** directory, this statement maps the user's **~/.config/eclipse** docker _host_ directory to the **/root** directory in the docker _container_.  
____  
### Timestamps
It is important to keep the time and date on docker _host_ files that have been created and/or modified by the docker _containter_ synchronized with the docker _host_'s settings. This can be accomplished as follows:

    -v /etc/localtime:/etc/localtime:ro  

____  
### About the X11 Server / GUI Stack
The **ewsdocker/debian-eclipse-php** image is built on the [ewsdocker/debian-base-gui](https://github.com/ewsdocker/debian-base-gui/wiki) docker image, which provides the **X11-Server** stack and several **GUI** system elements.  The **X11-Server** stack is configured in the _docker run_ command as follows:

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \

Since these options are _the same for all gui containers_, they should probably be the first options in the docker run command.
____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-eclipse-php/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Php 5.6](https://github.com/ewsdocker/debian-eclipse-php/wiki/Php-5.6)  
