### Docker Tags
____
The following table shows the relationship between the **tag** name, **branch** name, **debian** version, **eclipse** version, and **php** version:  

<table>
  <thead>
    <tr>
      <th colspan=4>Tags</th>
    </tr>
    <tr>
      <th>Label</th>
      <th>Docker</th>
      <th>GitHub</th>
      <th>debian-base-gui</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan=4>&nbsp;</td>
    </tr>
    <tr>
      <td><b>latest</b></td>
      <td>0.0.2</td>
      <td>master</td>
      <td>3.0.9</td>
    </tr>
    <tr>
      <td colspan=4>&nbsp;</td>
    </tr>
    <tr>
      <td><b>0.0.2</b></td>
      <td>0.0.2</td>
      <td>master</td>
      <td>3.0.9</td>
    </tr>
    <tr>
      <td><b>0.0.1</b></td>
      <td>0.0.1</td>
      <td>master</td>
      <td>3.0.9</td>
    </tr>
    <tr>
      <td colspan=4>&nbsp;</td>
    </tr>
  </tbody>
</table>  

____  

### About Docker Tags  

**docker pull** will pull the **latest** image by default.  

The Docker **edge** tag is based on the GitHub **master** source, which is the development version, and should be assumed to be **unstable**.  

Other Docker versions (branches or tags), if there are any, can be selected on the Docker [Tags](https://hub.docker.com/r/ewsdocker/debian-gimp/tags/) page; GitHub source tags can be selected in the **Branch** selection box.  

The most stable Docker version is the 3-number tag (1.x.x, 2.x.x) which ends in a 0 (1.x.0, 2.x.0).  This is intended to be a stable base tag. Otherwise it is a patch to the base tag, and is designed to apply fixes or experimental features.  When the fixes / features are stable, the middle number is increased by 1 and the last number is reset to 0, indicating a stable version and a new base tag.  
____  
[Command Line Interface&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-gimp/wiki/CommandLineInterface)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Home](https://github.com/ewsdocker/debian-gimp/wiki)  

