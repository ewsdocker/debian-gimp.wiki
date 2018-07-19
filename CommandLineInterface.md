## Command Line Interface

If a need arises for a command-line interface, maybe to install an additional application, plug-ins, do maintenance, etc., perform the following steps  

<ol>
  <li>If the container is not currently running, start (or restart) the <b>ewsdocker/debian-gimp</b> container;<br><br></li>  
  <li>After the GUI interface is presented, return to the docker <i>host</i> console (where the container was started) and enter the following docker <i>exec</i> command (substitute the name assigned to the container in the <i>docker run</i> command for <b>gimp</b> below:</li>  
<br>

    docker exec -it debian-gimp-0.0.2 /bin/bash  

  <li>When the startup has completed, a command prompt (<b>#</b>) will be presented.<br><br></li>  
  <li>The default user is <b>root</b>, and the default directory will be <b>/root</b> (which should have been re-mapped to a docker <i>host</i> folder by the docker <i>run</i> command).<br><br></li>  
  <li>To exit the command-line interface, type <b>exit</b> at the command prompt.<br><br></li>  
</ol>  

____  

#### Persisting Container Modifications
The changes made to a running container are volatile, to say the least.  They will disappear the next time a **docker rm** is performed on the container, or if the container was created (_docker run_) with the **--rm** option, and it is exited.  

Performing a **docker commit** command on the running container will save the container configuration in a new docker image.  Refer to the [Docker Commit - Commit a container](https://docs.docker.com/engine/reference/commandline/commit/#commit-a-container) example at [Docker Docs](https://docs.docker.com/).

____  
[Quick Start&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-gimp/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Docker Tags](https://github.com/ewsdocker/debian-gimp/wiki/DockerTags)  
