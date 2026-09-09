## Prerequisites

1. Install various utilities and prerequisites

        sudo apt-get install gpg

## Node.js

1. Download and install Node.js

        cd /var/tmp
        wget https://nodejs.org/dist/v24.21.0/node-v24.21.0-linux-x64.tar.xz  
        cd /usr/local
        sudo tar xvf /var/tmp/node-v24.21.0-linux-x64.tar.xz

2. Add to PATH

        vi ~/.bashrc

   Add

       export PATH=/usr/local/node-v24.21.0-linux-x64/bin/:/home/<username>/node_modules/.bin:${PATH}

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
        sudo apt-get update && sudo apt-get install influxdb

## Node-RED

1. Create a ```node-red``` user

        sudo groupadd -g 1001 node-red
        sudo useradd -m -d /home/node-red -s /bin/bash -c "Node-RED" -u 1001 -g node-red node-red

2. Install Node-RED

        sudo su - node-red 
        vi ~/.bashrc

    Add to ```PATH```

        export PATH=/usr/local/node-v24.21.0-linux-x64/bin/:/home/node-red/node_modules/.bin:${PATH}

    Install using ```npm```

        npm install node-red@"^4"
        exit

3. Create default file

        sudo vi /etc/default/node-red

   Contents

        NODE_TLS_REJECT_UNAUTHORIZED=0

4. Create Systemd unit

        sudo vi /etc/systemd/system/node-red.service

    Contents

        [Unit]
        Description=Node-RED
        After=network.target
        
        [Service]
        ExecStart=/usr/local/node-v24.21.0-linux-x64/bin/node /home/node-red/node_modules/.bin/node-red
        Restart=always
        User=node-red
        EnvironmentFile=/etc/default/node-red
        Environment=PATH=/home/node-red/bin:/usr/local/node-v24.21.0-linux-x64/bin/bin/:/home/node-red/node_modules/.bin:/usr/local/bin:/usr/bin:/bin
        
        [Install]
        WantedBy=multi-user.target

4. Reload Systemd and enable service

        sudo systemctl daemon-reload
        sudo systemctl enable node-red
        sudo systemctl start node-red

== Deluged

1. 

       
