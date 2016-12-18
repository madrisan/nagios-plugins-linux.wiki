**check_ifmountfs** - check whether the given filesystems are mounted

    [/etc/nrpe.d/check_ifmountfs]
    command[check_ifmountfs]=/usr/lib/nagios/plugins/check_ifmountfs / /boot/efi /home /var

##### Example of output
    > /usr/lib/nagios/plugins/check_ifmountfs / /boot/efi /home /var
    filesystems OK

    > /usr/lib/nagios/plugins/check_ifmountfs /nosuchfilesystem 
    filesystems CRITICAL /nosuchfilesystem unmounted!

##### Performance data
_none_