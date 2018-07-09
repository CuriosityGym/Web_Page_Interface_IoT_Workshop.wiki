# Welcome to the IoT Workshop!

## How to open the Web page
1. Power On the Wemos(ESP8266) using micro USB cable.
2. Connect your laptop/mobile's WiFi  to given Wemos(ESP8266) device.
3. Once your laptop/mobile is connected to Wemos(ESP8266), open a web browser on your laptop/mobile and type 192.168.4.1 in search box and press enter.
4. Now a configuration web page will open.
5. To use web page to configure Wemos(ESP8266), you will need the account on Blynk and IFTTT platforms.

## How to create Blynk project
### 1. DOWNLOAD BLYNK APP FOR ANDROID OR IOS
[Blynk for Android](https://play.google.com/store/apps/details?id=cc.blynk)
[Blynk for Iphone](https://itunes.apple.com/us/app/blynk-control-arduino-raspberry/id808760481?ls=1&mt=8)
 

### 2. GET THE AUTH TOKEN
In order to connect Blynk App and your hardware, you need an Auth Token.

Create a new account in the Blynk App.
Create a New Project. Then choose the board and connection you will use.
After the project was created, Blynk app will send you Auth Token over email.
Check your email inbox and find the Auth Token.

## How to create IFTTT applet
1. Download IFTTT app https://itunes.apple.com/us/app/blynk-control-arduino-raspberry/id808760481?ls=1&mt=8 or Go to https://ifttt.com/, create a new account.
2. Now click on "create new applet", select "Webhook" service for "THIS" part, click on "receives a web request",then enter an "EVENT NAME", then select GMAIL for THAT part, select "send an email" then enter the email id to send the mail and then click FINISH.
3. Now go to this link, https://ifttt.com/maker_webhooks (home page of Webhook service on IFTTT platform).
4. Click on documentation, new page will open and you will get KEY for your applet.
5. Event name format should be like this: iot_workshop_demo_1, one_button_3, any_event_name_6
6. Use this Event Name and Key in Web configuration page.
7. If you want to use IFTTT platform, in the configuration page select IFTTTT, then enter your key and in event name type box if your event name is "iot_workshop_demo_1" then type "iot_workshop_demo" only, dont add the number, number will be added by Wemos(ESP8266) depend upon how many times you press the button. You can press the button atmost 8 times. That means you can create 8 different applets named as iot_workshop_demo_1,iot_workshop_demo_2 .......... iot_workshop_demo_8.

## How to Use the Configuration Page.
1. We can run Blynk or IFTTT platform, depend upon what platform we have selected in Web Config Page.
2. First, enter the WiFi SSID and Password.
3. THen Select the IoT platform, Blynk or IFTTT.
4. If Blynk is selected, enter the Blynk Auth Token code.
5. If IFTTT is selected, enter the IFTTT Key and Event Name as described above.
6. Then Click on Submit button.
8. Now if you have selected Blynk, then open the Blynk app on your smartphone, and control BuiltIn Led on Wemos(ESO8266) using Blynk App.
9. If you have selected IFTTT, then press the button on given Wemos(ESP8266), and you will recieve an email.
