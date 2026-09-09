## Prerequisites

1. Install various utilities and prerequisites

        sudo apt-get install gpg        

## mqtt

1. Install ```mosquitto```

        sudo apt-get install mosquitto

## avahi

1. Install ```avahi```

        sudo apt install avahi-daemon libnss-mdns

2. Update contents of ```/etc/avahi/services/MQTT.service```

       <service-group>
         <name replace-wildcards="yes">%h</name>
         <service>
           <type>_housebus-mqtt._tcp</type>
           <port>1883</port>
         </service>
       </service-group>

## Influx OSS 1.x

1. Install ```influxdb```

        wget -q https://repos.influxdata.com/influxdata-archive.key
        gpg --show-keys --with-fingerprint --with-colons ./influxdata-archive.key 2>&1 | grep -q '^fpr:\+24C975CBA61A024EE1B631787C3D57159FC2F927:$' && cat influxdata-archive.key | gpg --dearmor | sudo tee /etc/apt/keyrings/influxdata-archive.gpg > /dev/null
        echo 'deb [signed-by=/etc/apt/keyrings/influxdata-archive.gpg] https://repos.influxdata.com/debian stable main' | sudo tee /etc/apt/sources.list.d/influxdata.list
        

