I created this project to test function push notification on iOS.
Step:
- install node.js on your computer
- create apns certificate, this project support two kinds of a certificate (p8 or pem)
- create pem file: (https://github.com/node-apn/node-apn/wiki/Preparing-Certificates)
- p8 file can get directly from apple certificate management tool
- copy these certificate to folder "config" and update certificate name in file "iOSPushnotification.js"
- using command line to start this server
+ navigate to this project
+ type command: "npm start"
- send POST request with url: "http://localhost:3000/notification"
Thanks
