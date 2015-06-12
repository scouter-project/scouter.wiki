# How To Install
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
This product includes GeoLite data created by MaxMind, available from
http://www.maxmind.com
download:  http://geolite.maxmind.com/download/geoip/database/GeoLiteCity.dat.gz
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
*scouter.conf*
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

## Client
### Prerequisite
* JRE 1.6+
* Windows(32/64bit), Linux(64bit) or MacOSX(64bit)