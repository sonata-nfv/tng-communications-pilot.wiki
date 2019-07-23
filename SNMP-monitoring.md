This wiki page holds the relevant information about the SNMP monitoring system implementated in the Communications pilot.

## Services offered

Ansible installs the SNMP service so that the instances of the Communication pilot are able to provide a pool of features enabling monitoring.

### SNMP agent service

The script `snmp-agent-communication.py` is used to read the values from WAC and MS VNFs and stores them in simple text files, so that they can be read by scripts called by `snmpd`. This means that this script just reads the values from the VNFs, normalizes them and calculates the mean values before storing them.  

This is a Python 3 script not compatible with Python 2.X.

### SNMP monitoring of processes

The `snmpd` daemon also enables the monitoring of process and the check of the current values as OID variables. As a first approach, to monitor the availability of the video-conference service, the pm2 daemon is going to be monitored. This process is in charge of launching all the Node processes required to get the service working and also watchs the running processes to restart services when they crash.

In order to achieve this we only need to add one line per process in the file: `/etc/snmp/snmpd.conf`:

**Process Monitoring:** `proc pm2-God-Daemon 1 1`

**Note:** During our test we detected that the process names with whitespaces are not correctly monitored. In order to work around this we changed the name which is used to launch pm2 setting an environment variable in the systemctl script (`/etc/systemd/system/pm2-root.service`):

`Environment=PM2_DAEMON_TITLE=pm2-God-Daemon`

##How to test if the the SNMP server is currently configured

`snmpwalk -v 3 -l authPriv -u "quobis-snmp" -a sha -A "5gt4ng00" -x aes -X "5gt4ng00" "192.168.56.101" .1.3.6.1.2.1.2.2.1.11`

For example, to get the value of the BW which is being consumed by all the VNF-MS instances, it is necessary to access the MIB below:
`snmpwalk -v 3 -l authPriv -u "quobis" -a sha -A "asterisk" -x aes -X "asterisk" "192.168.56.102" 'NET-SNMP-EXTEND-MIB::nsExtendOutNumLines."consumedBWVNFMS"'`

## How to acces the extended MIB variables
In order to include the variables neede for this project we used the extended MIB feature of `snmpd`. This is done by adding "extended" lines to `/etc/snmp/snmpd.conf` file.

The tables below includes the OID of custom variables added for this project:

### WAC VNF
|Variable|MIB|OID|
|---|---|---|
|Sippo Server Sessions |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"sippoServerSessions\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.19.115.105.112.112.111.83.101.114.118.101.114.83.101.115.115.105.111.110.115|
|Sippo Server Conferences |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"sippoServerConferences\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.22.115.105.112.112.111.83.101.114.118.101.114.67.111.110.102.101.114.101.110.99.101.115|

### MS VNF
|Variable|MIB|OID|
|---|---|---|
|Aggregated Outbound Bandwidth |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"aggOutBandwidth\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.15.97.103.103.79.117.116.66.97.110.100.119.105.100.116.104|
|Audio In NACKs |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"audioInNacks\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.12.97.117.100.105.111.73.110.78.97.99.107.115|
|Audio In Packets |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"audioInPackets\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.14.97.117.100.105.111.73.110.80.97.99.107.101.116.115|
|Audio Jitter Local |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"audioJitterLocal\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.16.97.117.100.105.111.74.105.116.116.101.114.76.111.99.97.108|
|Audio Jitter Remote |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"audioJitterRemote\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.17.97.117.100.105.111.74.105.116.116.101.114.82.101.109.111.116.101|
|Audio Out NACKs |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"audioOutNacks\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.13.97.117.100.105.111.79.117.116.78.97.99.107.115|
|Audio Out Packets |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"audioOutPackets\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.15.97.117.100.105.111.79.117.116.80.97.99.107.101.116.115|
|Audio Packet Lost |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"audioPacketLost\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.15.97.103.103.79.117.116.66.97.110.100.119.105.100.116.104|
|Audio Packet Lost Remote |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"audioPacketLostRemote\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.21.97.117.100.105.111.80.97.99.107.101.116.76.111.115.116.82.101.109.111.116.101|
|Video Bytes |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"videoBytes\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.10.118.105.100.101.111.66.121.116.101.115|
|Video Jitter |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"videoJitter\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.11.118.105.100.101.111.74.105.116.116.101.114|
|Video NACKs |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"videoNacks\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.10.118.105.100.101.111.78.97.99.107.115|
|Video Packet Lost |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"videoPacketLost\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.15.118.105.100.101.111.80.97.99.107.101.116.76.111.115.116|
|Video Packets |NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"videoPackets\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.12.118.105.100.101.111.80.97.99.107.101.116.115|
|Health check|NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"health\"|.1.3.6.1.4.1.8072.1.3.2.3.1.2.6.104.101.97.108.116.104|

In case of finding any issue with the corresponding OID, it is possible to use the command `snmptranslate`:
```
snmptranslate -On NET-SNMP-EXTEND-MIB::nsExtendOutputFull.\"currentPacketLoss\"
.1.3.6.1.4.1.8072.1.3.2.3.1.2.17.99.117.114.114.101.110.116.80.97.99.107.101.116.76.111.115.115
```

