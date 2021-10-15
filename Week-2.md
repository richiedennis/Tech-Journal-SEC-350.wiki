## Log Organization
* wget http://10.0.17.3/sec350/03-sec350.conf (add this to the /etc/rsyslog.d/ directory)
* Adjust authpriv configuration:
`set system syslog host 172.16.50.5 facility authpriv level info`
