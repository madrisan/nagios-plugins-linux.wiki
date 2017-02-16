**check_temperature** - monitors the hardware's temperature

    [/etc/nrpe.d/check_temperature]
    command[check_temp_zone0]=/usr/lib/nagios/plugins/check_temperature -t thermal_zone0 -w 80 -c 90

##### Usage note


temperature OK - 35.0 degrees C (thermal zone: 0, type: "acpitz") | temp=35C;0;103
