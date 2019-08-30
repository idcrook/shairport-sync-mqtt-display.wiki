# basic mosquitto config



## testing 

This assumes the mosquitto MQTT clients (`mosquitto_sub`/`mosquitto_pub`) are installed on your system (package `mosquitto-clients` on Raspbian)

```
# subscribe to topics
mosquitto_sub -v -d \
 -t shairport-sync/rpih1/artist \
 -t shairport-sync/rpih1/album  \
 -t shairport-sync/rpih1/title  \
 -t shairport-sync/rpih1/genre  \
 -t shairport-sync/rpih1/format \
 -t shairport-sync/rpih1/songalbum \
 -t shairport-sync/rpih1/volume \
 -t shairport-sync/rpih1/client_ip \
 -t shairport-sync/rpih1/active_start \
 -t shairport-sync/rpih1/active_end \
 -t shairport-sync/rpih1/play_start \
 -t shairport-sync/rpih1/play_end \
 -t shairport-sync/rpih1/play_flush \
 -t shairport-sync/rpih1/play_resume \
    -h mqttbrokerhost \
    -p 1883

# does not subscribe to "cover" (binary data) topic
```

this example assumes:
 - *mqtt.topic* in `config.secrets.yaml` is: `shairport-sync/rpih1`
 - `mqttbrokerhost` is configured as the MQTT host
   - may require `/etc/hosts` entry to work best
 - `-p` <PORT> is the well-known TCP port broker is listening on for MQTT (1883)

The command output should inform of the connection to MQTT broker and subscriptions.
And if `shairport-sync` is sending MQTT metadata to broker, the info should be output.

Here's an example snippet of the metadata topics to get an idea of what it looks like:

```
Client mosq/X8WkLwgIXaseXl8Flu received PUBLISH (d0, q0, r0, m0, 'shairport-sync/rpih1/play_flush', ... (0 bytes))
shairport-sync/rpih1/play_flush (null)
Client mosq/X8WkLwgIXaseXl8Flu received PUBLISH (d0, q0, r0, m0, 'shairport-sync/rpih1/album', ... (37 bytes))
shairport-sync/rpih1/album Sgt. Pepper's Lonely Hearts Club Band
Client mosq/X8WkLwgIXaseXl8Flu received PUBLISH (d0, q0, r0, m0, 'shairport-sync/rpih1/artist', ... (11 bytes))
shairport-sync/rpih1/artist The Beatles
```