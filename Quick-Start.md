Scouter do not require any external something except java.

***


## Server

### Prerequisite
* JDK 1.6+

### Start Server
1. Download scouter-yyyyMMdd.tar.gz - [Release Page](https://github.com/scouter-project/scouter/releases)
2. Extract /server directory to appropriate directory
3. Execute `startup.sh`(You can modify JVM Options in this file)
4. Done

```
  ____                  _
 / ___|  ___ ___  _   _| |_ ___ _ __
 \___ \ / __/   \| | | | __/ _ \ '__|
  ___) | (_| (+) | |_| | ||  __/ |
 |____/ \___\___/ \__,_|\__\___|_|
 Scouter version 0.0.1 20150602
 Open Source Performance Monitoring

System JRE version : 1.7.0_51
```
### Network Port
These ports can be changed in configuration file.
* UDP Receive Port : 6100
* TCP Service Port : 6200

### Configuration

#### Configuration file
You can configure server options by Adding or modifying(if exist) `server/conf/scouter.conf`
>If no options, all default value will be apply.

##### Example
*conf/scouter.conf*
```
# Service Port(Default : 6200)
service_port=7100

# UDP Receive Port(Default : 6100)
dataudp_port=7000

# DB directory(Default : ./database)
scouter_db=./my_db

# Log directory(Default : ./logs)
scouter_db=./my_log
```
For more options, refer Options page(Coming soon).
***


## Tomcat Agent
### Prerequisite
* JDK 1.5+(Required), 1.6+(Recommended)
* Tomcat 6 or 7

### Start Tomcat with Scouter agent
1. Download scouter-yyyyMMdd.tar.gz - [Release Page](https://github.com/scouter-project/scouter/releases)
2. Extract /agent/scouter.agent.jar file to appropriate directory
3. Append Tomcat java options. Refer [Java Options](Quick-Start#java-options)

4. ${TOMCAT_DIR}/bin/startup.sh
5. Done - You can see Scouter logo in catalina log.

### Java Options
Append below options in *${TOMCAT_DIR}/bin/catalina.sh or startup.sh*
```
JAVA_OPTS=" ${JAVA_OPTS} -javaagent:${appropriate_directory}/scouter.agent.jar"
JAVA_OPTS=" ${JAVA_OPTS} -Dscouter.config=${appropriate_directory}/scouter.conf"
JAVA_OPTS=" ${JAVA_OPTS} -Dscouter.name=${define_instance_name}"
```

### Network Port
These ports can be changed in configuration file.
* TCP Agent Port : Available port from 6600 by increment

### Configuration

#### Configuration file
You can configure agent options by modifying `${appropriate_directory}/scouter.conf`
>If no options, all default value will be apply.

##### Example
*${appropriate_directory}/scouter.conf*
```
# Scouter Server IP Address (Default : 127.0.0.1)
server_addr=175.84.2.8

# Scouter Server UDP Port (Default : 6100)
server_port=7000

# XLog Ignore Time(Default : 0, Unit : ms)
xlog_time_limit=1000
```
For more options, refer Options page(Coming soon).
***

## Client
### Prerequisite
* JRE 1.6+

### Start Client
1. Download suitable one of `scouter.client.product` - [Release Page](https://github.com/scouter-project/scouter/releases)
2. Extract all files to new directory
3. Execute scouter.exe(windows), scouter.app(osx) or scouter(linux)
4. You will see a dialog
5. Fill the authentication info and press OK button(If server is running)
6. The real-time chart will be shown.

**Example authentication info**
```
Server Address : 127.0.0.1:6200
ID : admin
password : admin
```

### User Guide
Coming soon