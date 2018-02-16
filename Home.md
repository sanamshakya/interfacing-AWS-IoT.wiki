Welcome to the interfacing-AWS-IoT wiki!

This wiki is meant to provide you with instructions and links to connect your device to [Eyantra IoT Platform](http://iot.e-yantra.com). The platform is backed by **AWS IoT**. So essentially you are connecting your devices to AWS IoT and publishing messages to AWS IoT Device Shadow service. 

The wiki covers how to connect devices, **ESP8266** and **Raspberry Pi**. We will use **ESP8266** with **Mongoose OS** to connect. Mongoose OS also supports other devices and so the same instructions are also valid to those devices. On **Raspberry Pi** we will create a **NodeJS app**.

AWS provides [aws-iot-device-sdk](https://aws.amazon.com/iot/sdk/) in different languages. In fact, we will be using **aws-iot-device-sdk for NodeJS** inside of Raspberry Pi. Mongoose OS has it's own library for communicating with AWS IoT. You can use [aws-iot-device-sdk](https://aws.amazon.com/iot/sdk/) in other languages on other devices in pretty much the same way. 

Clone or download this [repo](https://github.com/sanamshakya/interfacing-AWS-IoT) before going through further instructions. All the required codes are available in the above repo.

Follow instructions in following links to setup build environment and run app on devices. For **ESP8266** setup follow links 1 (if using Mongoose OS) and 2. For **Raspberry Pi** setup you only need link 3:
1. [Getting Started with Mongoose OS](https://github.com/sanamshakya/interfacing-AWS-IoT/wiki/Getting-started-with-Mongoose-OS)
2. [Connecting and publishing data to AWS IoT with ESP8266](https://github.com/sanamshakya/interfacing-AWS-IoT/wiki/Connecting-ESP8266-with-AWS-IoT)
3. [Connecting and publishing data to AWS IoT with Raspberry Pi](https://github.com/sanamshakya/interfacing-AWS-IoT/wiki/Connecting-Raspberry-Pi-with-AWS-IoT)

