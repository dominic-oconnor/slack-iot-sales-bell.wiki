_There may be a way to do this via CLI, but it was complicated enough via the GUI_
1. Open your Lambda function in the Web GUI, and click on the Triggers tab. Click Add Trigger
![alt tab](https://raw.githubusercontent.com/dominic-oconnor/slack-iot-sales-bell/master/images/lambdatriggers.png)
1. On the modal click the dotted box and choose IoT
![alt tab](https://raw.githubusercontent.com/dominic-oconnor/slack-iot-sales-bell/master/images/lambdatriggers2.png)
1. On the following modal enter the serial number for your IoT button
![alt tab](https://raw.githubusercontent.com/dominic-oconnor/slack-iot-sales-bell/master/images/lambdatriggers3.png)
1. Download the certificates for your button and follow the AWS instructions to configure your button. [More instructions here](http://docs.aws.amazon.com/iot/latest/developerguide/configure-iot.html)

