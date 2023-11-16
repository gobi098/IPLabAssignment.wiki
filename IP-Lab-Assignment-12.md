## Analyzing various Wi-Fi Traffic and performing wardriving
## Capture various Wi-Fi traffic as per the below instructions:
## Analyse the given parameters for each of the traffic files captured.
### a. Open Wi-Fi (No Password) - Personal
I was not able to capture the Open WiFi data as an Insider, and hence unable to answer the given questions.
### b. Wi-Fi with WPA2 – Personal (As an insider)
a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

Probe Request
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/a5609221-cda2-4520-8584-f7cd498a988f)

Probe Response
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/92c4d90d-9348-499e-b45e-206be6bc2226)

Authentication Request
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/a6580284-25b4-45e2-b028-77f06ff76a5c)

Authentication Response
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/1b4d75df-1d96-41ef-a65f-a67cf245ef9d)

Association Request
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/b41931e8-e245-4b42-9f27-fd2c513a20d1)

Association Response
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/27324ea5-16ce-40b5-9139-740d736a4eb8)

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

The below screenshot will give the information of 4 way handshake which has EAPOL protocol.
![Screenshot 2023-11-16 202114](https://github.com/gobi098/IPLabAssignment/assets/43345588/e9c55d83-7768-40c6-b027-df26aab1f9eb)

### c. Wi-Fi with WPA2 – Personal (As an outsider)
b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

As we are an outsider we will not be able to capture the handshake process.

c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.
Beacon Frame
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/18bf30a1-edfd-4dd2-82fa-c05002831856)

Probe Request
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/f4094276-697f-4924-8990-ac2363f3fb7c)

Probe Response
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/53d9cb5a-32cc-476c-9003-2a7c513c7878)

Acknowledgement
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/d0f85db9-49a7-47a9-8541-4b083580f27a)

Client making HTTPS request using Web Browser
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/25172b40-51c7-4f30-94d4-d6ede49201ae)

### d. Wi-Fi with WPA3 – Personal
d. Analyse the difference between key exchanges in wpa2 and wpa3.

I was not able to capture the WPA3 WiFi data as an Insider.

Comparing with the WPA2 PCAP file, we could observe that instead of Beacon Frame, Probe Request, and Probe Response, in WPA3 there are Clear-to-Send, Request-to-Send, Acknowledgement, and Data involved in the 802.11 packets.

### e. Wi-Fi with WPA2 – Enterprise
a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

Beacon Frame
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/20e15210-7a64-475a-9241-1512f21ec21d)

Probe Response
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/912cfa0b-17cb-406e-8f5d-9d3e85eeaf3a)

Acknowledgement
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/b4171169-320e-4397-8632-8e20cddd75d1)

Authentication
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/bf9b2f0d-3e76-44ed-b33e-d23d2f818127)

Request Identity
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/2e01f84f-5d57-4401-9c20-a959d219975f)

Response Identity
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/5e46aef2-eafb-4948-897f-cc45ad6fdbd6)

4 Way Handshake
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/d1e2b207-dcc7-4a92-87a9-67aeebbabab9)

Start
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/9efb1147-cd96-4748-9fd9-9bc2bceba45e)

f. Mark your observations on the difference between wpa2 personal and wpa2 enterprise on the protocol level using the traffic captured.

The main difference between WPA2-Personal and WPA2-Enterprise is the credentials that are used.

### WPA-2 Personal
![Screenshot 2023-11-16 205339](https://github.com/gobi098/IPLabAssignment/assets/43345588/355a1144-42be-42a6-a54e-be0423fbd0d9)

### WPA-2 Enterprise
![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/0df9e1be-3426-4ffd-b94b-2a9ecf4a85a0)

## Perform wardriving using Wigile (Mobile application) and record your observations on various technical and sensitive details related to Wi-Fi which are available public.

We are able to see the latitude and longitude location of the Access Point.

We are also able to see the Channel in which the Access Point is broadcasting the beacons.

We are able to see the AuthMode and MAC address of the Access Point.

The KML file was imported to Google Earth and the location of the different access points were seen in the map.

![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/5c59a0d5-bec6-4706-9188-ff555dd66c41)





