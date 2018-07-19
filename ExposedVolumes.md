## Exposed Volumes

The following are defined and exposed in the Dockerfile:

    VOLUME /library
    VOLUME /source
    VOLUME /userbin
    VOLUME /workspace

    WORKDIR /workspace  

<dl>
  <dt>workspace</dt>
    <dd>Maps the internal <b>/workspace</b> to the external (docker host) <b>eclipse-defined</b> <i>workspace</i> location</dd>
  <dt>userbin</dt>
    <dd>Maps the internal <b>/userbin</b> to the external (docker host) <b>container-defined</b> <i>bin</i> directory location</dd>
  <dt>library</dt>
    <dd>Maps the internal <b>/library</b> to the external (docker host) <b>user-defined</b> <i>library</i> location</dd>
  <dt>source</dt>
    <dd>Maps the internal <b>/source</b> to the external (docker host) <b>user-defined</b> <i>source</i> location</dd>
</dl>  

____  
