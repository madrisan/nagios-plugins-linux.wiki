**check_temperature** - monitors the hardware's temperature

    [/etc/nrpe.d/check_temperature]
    command[check_temp_zone0]=/usr/lib/nagios/plugins/check_temperature -t 0 -w 80 -c 90

##### Usage note

    This plugin monitors the hardware's temperature.
    It requires the sysfs tree /sys/class/thermal to be mounted and readable.
    Copyright (C) 2014-2021 Davide Madrisan <davide.madrisan@gmail.com>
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

##### Examples of output
    temperature OK - 42.0°C (thermal zone: 0 [CPUZ], type: "acpitz") | temp=42C;0;128
    temperature OK - 39.0°C (thermal zone: 2 [EXTZ], type: "acpitz") | temp=39C;0;128
    temperature OK - 39.0°C (thermal zone: 3 [LOCZ], type: "acpitz") | temp=39C;0;128
    temperature OK - 31.0°C (thermal zone: 4 [BATZ], type: "acpitz") | temp=31C;0;128
    temperature OK - 39.5°C (thermal zone: 6 [Virtual device], type: "pch_skylake") | temp=39C;0;115
    temperature OK - 41.0°C (thermal zone: 7 [Virtual device], type: "iwlwifi_1") | temp=41C
    temperature OK - 44.0°C (thermal zone: 8 [Virtual device], type: "x86_pkg_temp") | temp=44C

##### Performance data
   `temp`
