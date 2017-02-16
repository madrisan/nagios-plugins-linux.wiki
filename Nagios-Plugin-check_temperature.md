**check_temperature** - monitors the hardware's temperature

    [/etc/nrpe.d/check_temperature]
    command[check_temp_zone0]=/usr/lib/nagios/plugins/check_temperature -t thermal_zone0 -w 80 -c 90

##### Usage note

    This plugin monitors the hardware's temperature.
    Copyright (C) 2014 Davide Madrisan <davide.madrisan@gmail.com>
    Usage:
      check_temperature [-f|-k] [-t <thermal_zone_num>] [-w COUNTER] [-c COUNTER]
    Options:
      -f, --fahrenheit  use fahrenheit as the temperature unit
      -k, --kelvin      use kelvin as the temperature unit
      -t, --thermal_zone    only consider a specific thermal zone
      -w, --warning COUNTER   warning threshold
      -c, --critical COUNTER   critical threshold
      -h, --help      display this help and exit
      -V, --version   output version information and exit
    Examples:
      check_temperature -w 80 -c 90
      check_temperature -t 0 -w 80 -c 90

##### Example of output
    temperature OK - 35.0 degrees C (thermal zone: 0, type: "acpitz") | temp=35C;0;103

##### Performance data
   `temp`
