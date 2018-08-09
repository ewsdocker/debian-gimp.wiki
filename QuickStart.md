### Quick Start

The information on this page has been designed to get the **ewsdocker/debian-gimp** container built as quickly as possible.  

____  

**Installing ewsdocker/debian-gimp**  

The following scripts will download the selected **ewsdocker/debian-gimp** image, create a container, setup and populate the directory structures, create the run-time scripts, and install the application's desktop file(s).  

The _default_ values will install all directories and contents in the **docker host** user's home directory. Refer to [Mapping docker host resources to the docker container](https://github.com/ewsdocker/debian-gimp/wiki/QuickStart#mapping), below.  

<dl>
 <dt>ewsdocker/debian-gimp:9.5.3</dt><dd>
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-gimp-9.5.3:/root \
               --name=debian-gimp-9.5.3 \
           ewsdocker/debian-gimp:9.5.3 lms-setup  

  </dd>
 </dt>
</dl>

Assuming the values shown above, the following table shows the mapping of the _docker host directories_ to the corresponding _container volumes_:

<ul>
<table>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Docker Host Directory</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>/userbin</td>
   <td>~/bin</td>
  </tr>
  <tr>
   <td>/usrlocal</td>
   <td>~/.local</td>
  </tr>
  <tr>
   <td>/conf</td>
   <td>~/.config/docker</td>
  </tr>
  <tr>
   <td>/root</td>
   <td>~/.config/docker/debian-gimp-9.5.3
  </tr>
 </tbody>
</table>
</ul>
The following table shows the setting of container value(s):  
<ul>
<table>
 <thead>
  <tr>
   <th>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>LMS_BASE</td>
   <td>set to same value as /usrlocal<br>&nbsp;&nbsp;(used only for **lms-setup**)</td>
  </tr>
 </tbody>
</table>
</ul>  

____  

**Running the installed scripts**

After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:
<ol>
 <li>the executable scripts have been copied to **~/bin**;</li>
 <li>the application desktop file(s) have been copied to **~/.local/share/applications**, and are availablie in any _task bar_ menu;</li>
 <li>the associated **debian-gimp-"version"** executable script (shown below) will be found in **~/.local/bin**, and _should_ be customized with proper local volume names;</li>
</ol> 

____  

**Executable scripts**  


<dl>
 <dt>ewsdocker/debian-gimp:9.5.3</dt><dd>
  
    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/Pictures:/pictures \
               -v ${HOME}/Artwork:/artwork \
               -v ${HOME}/workspace-gimp-9.5.3:/workspace \
               -v ${HOME}/.config/docker/debian-gimp-9.5.3:/root \
               --name=debian-gimp-9.5.3 \
           ewsdocker/debian-gimp:9.5.3  

  </dd>
 </dt>
</dl>

____  
<a name="mapping"></a>  

**Mapping docker host resources to the docker container**  

The following is a list of exposed volumes and the intended use.  

Be aware that any **Docker host directory** or **Docker volume** can be mapped to an arbitrary **Docker container directory** in the **docker run** command... this can have disasterous results if mapping overlays a container system directory.  

If a listed **Docker container** volume is not provided, it will default to an internal **Docker container** directory, and will not be persisted between **docker run** commands.  

<ul>
<table>
 <tbody>
  <tr>
    <td>**/workspace**</td>
    <td>
      Maps the **/workspace** directory on the docker _container_ to the user-defined **workspace** directory on the docker _host_.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**-v ${HOME}/workspace:/workspace**
      <br><br>
      will map the **/workspace** directory on the docker _container_ to the user's **~/workspace** directory on the docker _host_.
    </td>
  </tr>
  <tr><td colspan=2>&nbsp;</td></tr>
  <tr>
    <td >**/userbin**</td>
    <td>
      Maps the **/userbin** directory on the docker _container_ to the user's **~/bin** directory on the docker _host_.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**-v ${HOME}/bin:/userbin**
      <br><br>
      will map the **/userbin** directory on the docker _container_ to the user's **~/bin** directory on the docker _host_.
    </td>
  </tr>
 </tbody>
</table>  
</ul>  

____  
**Persistence**  

In order to persist the Eclipse application state, a location on the docker _host_ must be provided to store the necessary information.  This can be accomplished with the following volume option in the run command:

    -v ${HOME}/.config/docker/debian-gimp-"version":/root  

Since the information is stored in the docker _container_ **/root** directory, this statement maps the user's **~/.config/docker/debian-gimp-"version"** docker _host_ directory to the **/root** directory in the docker _container_.  
____  
**Timestamps**  

It is important to keep the time and date on docker _host_ files that have been created and/or modified by the docker _containter_ synchronized with the docker _host_'s settings. This can be accomplished as follows:

    -v /etc/localtime:/etc/localtime:ro  

____  
**About the X11 Server / GUI Stack**  

The **ewsdocker/debian-gimp** image is built on the [ewsdocker/debian-base-gui](https://github.com/ewsdocker/debian-base-gui/wiki) docker image. This docker images provide the **X11-Server** stack and several **GUI** system elements.  The **X11-Server** stack is configured in the _docker run_ command as follows:

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \

Since these options are _the same for all gui containers_, they should probably be the first options in the docker run command.
____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-gimp/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Command-line Interface](https://github.com/ewsdocker/debian-gimp/wiki/CommandLineInterface)  
