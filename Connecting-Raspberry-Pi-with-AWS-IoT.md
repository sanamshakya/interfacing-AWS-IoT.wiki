# A NodeJS app on Raspberry Pi that sends and receives arbitrary data to AWS IoT

## Overview
This is a project to send DHT data to AWS IoT. It publishes data to a thing shadow in AWS-IOT.

## Steps:
 1. Login to IoT dashboard available in following [link](http://ec2-13-229-107-106.ap-southeast-1.compute.amazonaws.com/login) with the provided user id and password
 2. Create a thing in the dashboard 
 3. Create devices under thing as:
     * Temperature, double
     * Humidity, double
     * LED, boolean, actuator
[[/img/adding_device.png|adding devices]]
 4. Download certificates and keep them in a separate folder
 5. View the thing properties by clicking GENERATE CLIENT button in dashboard. 
[[/img/Thing_properties.png]]
Note the clientID and deviceXX.XX in the pop-up. In later instruction these will be needed in the code.
 6. In explorer, go to *interfacing-AWS-IoT/RPi/test-js/* folder
 7. Copy downloaded files: certificate.crt.pem, private.key.pem, public.key.pem and rootCA.pem in test-js folder
 8. Edit conf1.json file present in aws-dht-js/fs by replacing "???" with the required values according to thing settings found in step 5.
 9. Now edit the init.js file by replacing "??.??" with the required values as found in step 5.
 10. Connect the DHT sensor by connecting:

 | DHT pins | ESP8266 Dev Kit pins |
 |--------- | ---------------------- |     
 |      + | 3.3V |
 |      out | GPIO5 |
 |       - | GND |

Refer diagram below for pinout of ESP8266 NodeMCU DevKit

[[img/nodemcu_pins.png]]
 
 11. In terminal go to awa-dht-js folder to build and flash the app
 12. Go to dashboard, check if values are updated and control the led 




