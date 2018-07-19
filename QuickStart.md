## Quick Start

The information on this page has been tailored to get the **ewsdocker/debian-gimp** container built as simply as possible.  

____  

### Downloading ewsdocker/debian-gimp (optional)

<ul>  

Although downloading the **ewsdocer/debian-gimp** docker _image_ to the local docker _host_ is not required (it will be loaded automatically on the first run), it can be useful to pre-load the docker _image_ so there is no waiting when the need for the docker _container_ arises.  

    docker pull ewsdocker/debian-gimp

will download the **latest** version to the docker _host_.  The following command

    docker pull ewsdocker/debian-gimp:0.0.2  

will download the **0.0.2** version of the docker _image_, and the command  
  
      docker pull ewsdocker/debian-gimp:edge  
  
will download the **edge** version to the docker _host_.  

</ul>  

____  

#### Installing ewsdocker/debian-gimp  
<ul>  
The following <b>Docker</b> command will install <b>ewsdocker/debain-gimp</b> and setup the host interface structures.  This procedure needs to be performed <i>once</i> for each release of <b>ewsdocker/debian-gimp</b>.

    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-gimp:/root \
               --name=debian-gimp-0.0.2 \
           ewsdocker/debian-gimp:0.0.2 lms-setup  

</ul>  

____  

#### Starting the ewsdocker/debian-gimp container  

Following the installation, an application desktop file will be installed in the <b>~/.local/share/applications</b> folder on the docker host, and a link to execute the <b>Docker</b> run statement in the <i>Graphics</i> desktop menu catagory.  

Also, the container can be started manually by running the <b>debian-gimp docker run</b> file (<i>debian-gimp-0.0.2</i>) in the <b>~/.local/bin</b> folder:  

    ~/.local/bin/debian-gimp-0.0.2  

The file contains a <b>bash</b> command script:  

    docker run -e DISPLAY=unix${DISPLAY} \  
               -v /tmp/.X11-unix:/tmp/.X11-unix \  
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \  
               -v /etc/localtime:/etc/localtime:ro \  
               -v ${HOME}/.config/docker/debian-gimp:/root \  
               -v ${HOME}/Pictures:/pictures \  
               -v ${HOME}/workspace:/workspace \  
               -v /media/sf_Stories:/artwork \  
               --name=debian-gimp-0.0.2 \  
           ewsdocker/debian-gimp:0.0.2  

The default location of this file is <b>~/.local/bin/debian-gimp-0.0.2</b>. It should be modified to personalize the final volumes: <i>/pictures</i>, <i>/workspace</i> and <i>/artwork</i>.  

 ____  

### Displaying the container _version_ information.
<ul>  

The following command 

    docker run --rm ewsdocker/debian-gimp:0.0.2 lms-version  

will display the image build information.  The output should look something like:

    ewsdocker/debian-gimp:0.0.2 (gimp 5.2.11), 2018-07-14 @ 22:23:57
    ewsdocker/debian-base-gui:3.0.9 (debian-base-gui:3.0.9), 2018-07-14 @ 19:19:00
    ewsdocker/debian-base:3.0.9 (debian-9.4), 2018-07-14 @ 19:10:00
    Debian v. 9.4  

</ul>  

____  
[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-gimp/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Command-line Interface](https://github.com/ewsdocker/debian-gimp/wiki/CommandLineInterface)  
