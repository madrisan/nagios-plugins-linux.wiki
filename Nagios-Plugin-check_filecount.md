**check_filecount** - returns the number of files found in one or more directories

    [/etc/nrpe.d/check_filecount]
    command[check_filecount]=/usr/lib/nagios/plugins/check_filecount -r -f -w 200 -c 250 /var/tmp/myapp

##### Usage note

    This plugin returns the number of files in one or more directories.
    Copyright (C) 2022 Davide Madrisan <davide.madrisan@gmail.com>

    Usage:
      check_filecount [-w COUNTER] [-c COUNTER DIR] [-f] [-l] [-r] [-u] DIR [DIR...]

    Options:
      -f, --regular-files      count regular files only
      -l, --ignore-symlinks    ignore symlinks
      -r, --recursive          check recursively each subdirectory
      -u, --ignore-unknown     ignore file with type unknown
      -w, --warning COUNTER    warning threshold
      -c, --critical COUNTER   critical threshold
      -v, --verbose   show details for command-line debugging (Nagios may truncate output)
      -h, --help      display this help and exit
      -V, --version   output version information and exit

    Note:
      By default, this plugin counts files and directories of DIR not recursively.
      If the filesystem does not provide the type of files and the --ignore-unknown
      option has been selected, the file number will be zero.  If this option is not
      specified, any file type restriction will be silently ignored and all files
      counted.  Only some filesystems (among them: Btrfs, ext2, ext3, and ext4) have
      full support for returning file types.  See the readdir(3) manpage.

    Examples:
      check_filecount -l -r /tmp
      check_filecount -w 150 -c 200 -f -r /var/log/myapp /tmp/myapp

##### Example of output

    > /usr/lib/nagios/plugins/check_filecount -w 3500 -c 4000 -f -r /tmp /var/tmp
    filecount WARNING - total number of files: 3947 | /tmp=2170 /var/tmp=1777 
