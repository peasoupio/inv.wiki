## Pre-generated packages
All available here: https://github.com/peasoupio/inv/releases.
Here is an example how to extract:
```tar -xvf inv-#.tar.gz```  
Executables are located at ${extract_location}/bin.
Confirmed supported OS'es:  
1. Windows 7 and up
2. Linux
3. Unix (Freebsd)
4. MacOS

These are the available options:
```
Generate a new sequence:
usage: inv [options] <pattern>...
Options:
 <pattern>   Execute an Ant-compatible file pattern
             (p.e *.groovy, ./**/*.groovy, ...)

             Pattern is expandable using a space-separator
             (p.e myfile1.groovy myfile2.groovy)
           
 -e,--exclude <label>   Exclude files if containing the label
 -s,--from-scm <file>   Process the SCM file to extract or update sources
 -x,--debug             Enable debug logs

Manage or view an old sequence:
usage: inv [options]
 -d,--delta <previousFile>   Generate a delta from a recent execution in
                             STDIN compared to a previous execution
 -g,--graph <type>           Print the graph from STDIN of a previous
                             execution
 -h,--html                   Output generates an HTML file
```


## Maven
```
<dependency>
    <groupId>io.peasoup</groupId>
    <artifactId>inv</artifactId>
    <version>0.4-beta-SNAPSHOT</version>
</dependency>
```
(NOTE : Snapshots need to be downloaded from this repository: https://oss.sonatype.org/content/repositories/snapshots/) 

This how you would call Inv from inside a Java/Groovy application:  
```java
~/MyJavaClass.java

import io.peasoup.inv.InvHandler;
import io.peasoup.inv.InvInvoker;

import java.io.File;

public class MyJavaClass {

    void startInv() {
        InvHandler inv = new InvHandler();
        InvInvoker.invoke(inv, new File("my-inv-script-file"));

        inv.call();
    }
}
```

## Docker
Dockerhub page: https://hub.docker.com/repository/docker/peasoupio/inv

This how you would call Inv using Docker: 
```
~/Dockerfile

FROM peasoupio/inv:0.4-beta-SNAPSHOT
ENV INV_HOME /invfiles

ADD ./my-inv-script-file /invfiles/
ADD ./my-inv-script-file2 /invfiles/

ENTRYPOINT ["inv", "*"]
```
NOTE: The Inv docker image exposes the same options as the pre-generated packages