### Prerequisites  
JDK 8 or higher

### Pre-generated packages

All available here: https://github.com/peasoupio/inv/releases.
Here is an example of how to extract:
```tar -xvf inv-#.tar.gz```  
  
Executables are located at ${extract_location}/bin.
Confirmed supported OS'es:  
1. Windows 7 and up
2. Linux
3. Unix (Freebsd)
4. MacOS

These are the available options:
```
Inv.

Usage:
  inv (run|test|syntax) [-d | -x] [-s] [-e <exclude>] <include>...
  inv repo (run|create) [-d | -x] [-s] <repoFile>
  inv composer [-d | -x] [-s]
  inv init [-d | -x] [-s] <repoFile>
  inv promote [<runIndex>] 
  inv delta <base> <other>
  inv graph (plain|dot) <base>
  
Options:
  run          Load and execute INV files.
  test         Load and execute a unit test script
  syntax       Test the syntax of an INV or REPO file.
  repo         Run or create a REPO folder.
  composer     Start Composer dashboard
  init         Start Composer dashboard from an REPO file.
  promote      Promote a run.txt as the new base.
  delta        Generate delta between two run files.
  graph        Generate a graph representation.
  -d --debug   Debug out. Excellent for troubleshooting.
  -x --system  Print system troubleshooting messages.
  -s --secure  Enable the secure mode for script files.
  -e --exclude Exclude files from loading.
  -h --help    Show this screen.
  
Parameters:
  
  <include>    Indicates the files to include.
               It is Ant-compatible 
               (p.e *.groovy, ./**/*.groovy, ...)
               It is also expandable using a space-separator
               (p.e myfile1.groovy myfile2.groovy)
  <exclude>    Indicates the files to exclude.
               Exclusion is predominant over inclusion
               It is Ant-compatible 
               (p.e *.groovy, ./**/*.groovy, ...)
  <repoFile>   The REPO file location. The file can be local
               or remote, using an URL.
               When using "run": 
                   You can use a file ending with 'repo-list.txt'
                   for it to list all your repo file references.
                   Each line must equal to the absolute path
                   of your REPO file on the current filesystems.
  <runIndex>   The run index whose promotion will be granted.
               Runs are located inside INV_HOME/.runs/ 
               By default, it uses the latest successful run
               location.
  <base>       Base file location
  <other>      Other file location
  plain        No specific output structure
  dot          Graph Description Language (DOT) output structure
```

### Maven
```xml
<dependency>
    <groupId>io.peasoup</groupId>
    <artifactId>inv</artifactId>
    <version>0.6-beta-SNAPSHOT</version>
</dependency>
```
(NOTE : Snapshots need to be downloaded from this repository: https://oss.sonatype.org/content/repositories/snapshots/) 

### Choco (Windows package installer)
```powershell
choco install inv --pre 
```
Take a look at: https://chocolatey.org/packages/inv

### Docker
Dockerhub page: https://hub.docker.com/repository/docker/peasoupio/inv

This how you would call Inv using Docker:
###### Dockerfile 
```docker
FROM peasoupio/inv:0.6-beta-SNAPSHOT
ENV INV_HOME /invfiles

COPY ./my-inv-script-file /invfiles/
COPY ./my-inv-script-file2 /invfiles/

ENTRYPOINT ["inv", "run", *"]
```
NOTE: The Inv docker image exposes the same options as the pre-generated packages

### Using INV
#### By default
Visit [here](https://github.com/peasoupio/inv/wiki/Quick-example) for a complete and simple example on how to use *INV* using *Groovy*. 

#### Inside a Java application
This how you would call Inv from inside a Java/Groovy application:  
###### MyJavaClass.java
```java
import io.peasoup.inv.run.InvHandler;
import io.peasoup.inv.run.InvInvoker;

import java.io.File;

public class MyJavaClass {

    void startInv() {
        InvExecuter executor = new InvExecutor();
        InvInvoker.invoke(new InvHandler(executer), new File("my-inv-script-file"));
    
        // Does the actual processing
        executor.execute();
    }
}
```