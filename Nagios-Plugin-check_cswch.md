**check_cswch** - monitors the total number of context switches across all CPUs

    [/etc/nrpe.d/check_cswch]
    command[check_cswch]=/usr/lib/nagios/plugins/check_cswch 1 2

##### Example of output
    cswch OK - number of context switches/s 1317 | cswch/s=1317

##### Performance data
`cswch/s`

#### Documentation
LINFO (The Linux Information Project) - [Context Switch](http://www.linfo.org/context_switch.html)
