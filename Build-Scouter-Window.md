### Download Scouter
  https://github.com/scouter-project/scouter/archive/master.zip

  Extract the zip file to any directory(ex /app/scouter-master)

### Setup JDK1.7
   http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html

### Setup  Ant
1. download ant package

   http://ant.apache.org

2. extract the file to any directory

3. set env

   export ANT_HOME=/app/scouter-master/apache-ant-1.9.5

### Make executable
cd c:\app\scouter-master\.

..\apache-ant-1.9.6\bin\ant -Dfile.encoding=UTF8 -buildfile ./scouter.deploy/build.xml
