# Project 5: Customized Linux Boot and Logging System
**Student:** Priyanshu Kushwaha (25SCSE1300013}
**OS:** Ubuntu 26.04.1 LTS (VirtualBox)
## Files
-'grub', 'grub.bak'; GRUB menu (5s) & 'loglevel-4'
'50-custom.conf'; Custom 'esyslog' rule for '/var/log/custom_boot.log'
'custom_boot': 'logrotate' config ('su root syslog', daily, rotate 7)
'custom_boot.log': Captured Kernel & auth logs
'journal_out.txt': Persistent 'journalctl -b' logs
