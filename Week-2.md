## Log Organization
* Rsyslog Config file:

`wget http://10.0.17.3/sec350/03-sec350.conf (add this to the /etc/rsyslog.d/ directory)`
* Adjust authpriv configuration:

`set system syslog host 172.16.50.5 facility authpriv level info`
* Copy over splunk file: 

`wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm`
* Install and start splunk:

`rpm -ivh splunk-8.0.5.rpm`

`cd /opt/splunk/bin`

`./spunk start --accept-license`

`./splunk enable boot-start`