## Command Line Interface
From time-to-time there will be a reason that a command-line interface is required.  Perhaps to add a new Php module, install/maintain a library, or maybe to test a Php script outside of the Eclipse environment.

To do this,  

<ol>
  <li>If the container is not currently running, start (or restart) the <b>ewsdocker/debian-eclipse-php</b> container;</li>  
  <li>After the GUI interface is presented, return to the docker <i>host</i> console (where the container was started) and enter the following docker <i>exec</i> command:</li>  

    docker exec -it debian-eclipse-php /bin/bash  

  <li>When the startup has completed, a command prompt (<b>#</b>) will be presented.</li>  
  <li>The default user is <b>root</b>, and the default directory will be <b>/root</b> (which may have been re-mapped to a docker <i>host</i> folder by the docker <i>run</i> command).</li>  
  <li>To exit the command-line interface, type <b>exit</b> at the command prompt.</li>  
</ol>  

____  
### Persisting Container Modifications
The changes made to a running container are volatile, to say the least.  They will disappear the next time a **docker rm** is performed on the container, or if the container was created (_docker run_) with the **--rm** option, and it is exited.  

Performing a **docker commit** command on the running container will save the container configuration in a new docker image.  Refer to the [Docker Commit - Commit a container](https://docs.docker.com/engine/reference/commandline/commit/#commit-a-container) example at [Docker Docs](https://docs.docker.com/).

____  
#### HINT
To make it easier to move files between the docker _host_ and the docker _container_ an additional folder, such as <b>/source</b> or <b>/library</b>, should be set up as an interface to the docker _host_ file system.  Refer to the [Quick Start](https://github.com/ewsdocker/debian-eclipse-php/wiki/QuickStart) Wiki page for information about creating this mapping.  

____  
[Node.js&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-eclipse-php/wiki/Eclipse)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Docker Tags](https://github.com/ewsdocker/debian-eclipse-php/wiki/DockerTags)  
