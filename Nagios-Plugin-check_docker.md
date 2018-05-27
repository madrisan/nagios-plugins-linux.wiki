**check_docker** - returns some runtime metrics exposed by Docker

    [/etc/nrpe.d/check_docker]
    command[check_clock]=/usr/lib/nagios/plugins/check_docker --image nxing -c 5:

##### Usage note

    This plugin returns some runtime metrics exposed by Docker
    Copyright (C) 2018 Davide Madrisan <davide.madrisan@gmail.com>
    Usage:
      check_docker [-w COUNTER] [-c COUNTER] ...
    Options:
      -i, --image IMAGE   limit the investigation to the a docker image only
      -w, --warning COUNTER    warning threshold
      -c, --critical COUNTER   critical threshold
      -v, --verbose   show details for command-line debugging (Nagios may truncate output)
      -h, --help      display this help and exit
      -V, --version   output version information and exit
    Examples:
      check_docker -w 100 -c 120
      check_docker --image nxing -c 5:

##### Examples of output

When no image is set at command line, *check_docker* displays the number of all the running instances,
grouped by image name, followed by the total number of running containers:

    docker OK: 4 running container(s) | containers_redis=1 containers_nginx=3 containers_total=4

otherwise only the number of containers running the given image are displayed:

    docker OK: 3 running container(s) of type "nginx" | containers_nginx=3

##### Performance data

When no image is set at command line:

`containers_${image1}` ... `containers_${imageN}` `containers_total`

otherwise:

`containers_${image}`
