### Docker Tags
____
The following table shows the relationship between the **tag** name, **branch** name, **debian** version, **eclipse** version, and **php** version:  

<table>
  <thead>
    <tr>
      <th colspan=5>Tags</th>
    </tr>
    <tr>
      <th>Label</th>
      <th>Docker</th>
      <th>GitHub</th>
      <th>debian-base-gui</th>
      <th>Eclipse</th>
      <th>Php</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>edge</td>
      <td>1.1.6</td>
      <td>master</td>
      <td>3.0.6</td>
      <td>4.7.3a (Oxygen-3a)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td>latest</td>
      <td>1.1.5</td>
      <td>master</td>
      <td>3.0.5</td>
      <td>4.7.3a (Oxygen-3a)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td>stable</td>
      <td>1.1.0</td>
      <td>master</td>
      <td>3.0.4</td>
      <td>4.7.3a (Oxygen-3a)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td colspan=6>&nbsp;</td>
    </tr>
    <tr>
      <td>1.1.5</td>
      <td>1.1.5</td>
      <td>master</td>
      <td>3.0.5</td>
      <td>4.7.3a (Oxygen-3a)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td>1.1.4</td>
      <td>1.1.4</td>
      <td>master</td>
      <td>3.0.5</td>
      <td>4.7.3a (Oxygen-3a)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td>1.1.3</td>
      <td>1.1.3</td>
      <td>master</td>
      <td>3.0.4</td>
      <td>4.7.3a (Oxygen-3a)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td>1.1.2</td>
      <td>1.1.2</td>
      <td>master</td>
      <td>3.0.4</td>
      <td>4.7.3a (Oxygen-3a)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td>1.1.0</td>
      <td>1.1.0</td>
      <td>master</td>
      <td>3.0.4</td>
      <td>4.7.3a (Oxygen-3a)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td colspan=6>&nbsp;</td>
    </tr>
    <tr>
      <td>1.0.4</td>
      <td>1.0.4</td>
      <td>master</td>
      <td>2.1.1</td>
      <td>4.7.3a (Oxygen-3a)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td>1.0.3</td>
      <td>1.0.3</td>
      <td>master</td>
      <td>2.1.1</td>
      <td>4.7.3a (Oxygen-3a)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td>1.0.2</td>
      <td>1.0.2</td>
      <td>master</td>
      <td>2.1.1</td>
      <td>4.7.3a (Oxygen-3a)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td>1.0.1</td>
      <td>1.0.1</td>
      <td>master</td>
      <td>2.1.1</td>
      <td>4.7.3 (Oxygen-3)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td>1.0.0</td>
      <td>1.0.0</td>
      <td>master</td>
      <td>2.1.0</td>
      <td>4.7.2 (Oxygen-2)</td>
      <td>5.6.35</td>
    </tr>
    <tr>
      <td colspan=6>&nbsp;</td>
    </tr>
  </tbody>
</table>  

**NOTES**:  
  - The **highest numbered** Docker tag (e.g. - _2.0.0_) is the same as the Docker **latest** tag.  
----
## About Docker Tags  

**docker pull** will pull the **latest** image by default.  

The Docker **edge** tag is based on the GitHub **master** source, which is the development version, and should be assumed to be **unstable**.  

Other Docker versions (branches or tags), if there are any, can be selected on the Docker [Tags](https://hub.docker.com/r/ewsdocker/debian-eclipse-php/tags/) page; GitHub source tags can be selected in the **Branch** selection box.  

The most stable Docker version is the 3-number tag (1.x.x, 2.x.x) which ends in a 0 (1.x.0, 2.x.0).  This is intended to be a stable base tag. Otherwise it is a patch to the base tag, and is designed to apply fixes or experimental features.  When the fixes / features are stable, the middle number is increased by 1 and the last number is reset to 0, indicating a stable version and a new base tag.  
____  
[Command Line Interface&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-eclipse-php/wiki/CommandLineInterface)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Home](https://github.com/ewsdocker/debian-eclipse-php/wiki)  

