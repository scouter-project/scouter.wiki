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

### Package Build
cd c:\app\scouter-master\.

..\apache-ant-1.9.6\bin\ant -Dfile.encoding=UTF8 -buildfile ./scouter.deploy/build.xml


### Client

## Eclipse Indigo setup
https://eclipse.org/downloads/packages/release/indigo/sr2

## extrace to
C:\scouter\eclipse

## start eclipse 
  workspace : C:\scouter\workspace

## GET plugin setup

1. click : Help/Install New software  
2. set update site
   http://download.eclipse.org/tools/gef/updates-pre-3_8/releases/
3. click GEF 3.7.2
   