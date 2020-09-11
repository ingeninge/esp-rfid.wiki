Welcome to the esp-rfid wiki!
this is not the offitial esp-rfid wiki, it is more or less a faq for me and could help you as well.

To use MQTT to trigger the relay you have to send a JSON string including the IP of the ESP-RFID.
To test it you can try mosquitto_pub on linux:
`mosquitto_pub -h Your.MQTT.Broker.IP -t testrfid -m '{"doorip":"192.168.2.98","cmd":"opendoor"}'`