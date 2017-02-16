**check_paging** - check the memory and swap paging

    [/etc/nrpe.d/check_paging]
    command[check_paging]=/usr/lib/nagios/plugins/check_paging --swapping -w 10 -c 25

##### Usage note

    This plugin checks the memory and swap paging.
    Copyright (C) 2014,2015 Davide Madrisan <davide.madrisan@gmail.com>
    Usage:
      check_paging [-p] [-s] -w PERC -c PERC
    Options:
      -p, --paging    display the page reads and writes
      -s, --swapping  display the swap reads amd writes
      -h, --help      display this help and exit
      -V, --version   output version information and exit
    Examples:
      check_paging --paging --swapping -w 10 -c 25

##### Example of output
    paging OK: 0 majfault/s | vmem_pgpgin/s=15116 vmem_pgpgout/s=0 vmem_pgfault/s=274 vmem_pgmajfault/s=0 vmem_pgfree/s=6725 vmem_pgsteal/s=0 vmem_pgscand/s=0 vmem_pgscank/s=0, vmem_pswpin/s=0, vmem_pswpout/s=0

##### Performance data
`vmem_pgpgin/s` `vmem_pgpgout/s` `vmem_pgfault/s` `vmem_pgmajfault/s` `vmem_pgfree/s` `vmem_pgsteal/s` `vmem_pgscand/s` `vmem_pgscank/s` `vmem_pswpin/s` `vmem_pswpout/s`
