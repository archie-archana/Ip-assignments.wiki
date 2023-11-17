## 1.Capture various Wi-Fi traffic as per the below instructions:


![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/50c7d248-0a73-4bab-8c6e-bb6491dce187)

The client authentication process consists of the following:

* Access points (APs) continuously send out beacon frames which are picked up by nearby WLAN clients, advertising their SSIDs and data rates
* The client broadcasts probe request frames on every channel, to all APs. Probe requests advertise the mobile stations supported data rates and 802.11 capabilities such as 802.11n
* Access points within range respond with a probe response frame, advertising the SSID (wireless network name), supported data rates, encryption types if required, and other 802.11 capabilities of the AP
* The client decides which AP is the best for access (based on compatibility with received probe responses) and sends an authentication request to the AP it deems best to connect to
* The access point sends an authentication reply, inviting the client to authenticate to the SSID
Upon successful authentication, the client sends an association request frame to the access point
* The access point will reply with an association response with a success message, granting network access to the client
* The client is now able to pass traffic to the access point

### a.Open Wi-Fi (No Password) -Personal


## b.Wi-Fi with WPA2 –Personal (As an insider)

### Probe Request:

Probe requests are sent by a station to elicit information about access points, in particular to determine if an access point is present or not in the nearby environment

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/730a25b6-ef3e-42a5-bd50-483883c55e26)

### Probe Response:

          The probe response contain the Requested Information elements that may have been requested by the probing station.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/26f0941d-1021-4ba0-b039-802b2520ebfc)

### Authentication Request 

The initial purpose of the authentication frame is to validate the device type verify that the requesting station has proper 802.11 capability to join the cell. This exchanged is based on simple two-frame (Auth Request &  Auth Response).

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/0aa2bc70-c60f-41ad-8354-debf421f7c7a)

### Authentication Response
the 2nd Auth Frame (Auth Response) of the Open System frame exchange. As you can see here, Auth Seq Number is 2 indicating this is Auth Response frame. Also status code is 0 indicating successful Open System Authentication.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/76cf8e8d-8ab4-4dc8-a51b-1cb0e96c50af)


### Association Request
        Requesting end  send association requests to access point requesting to join the BSS. This frame includes all its capabilities.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/e0bdc307-abd9-4220-b684-747e63974b07)


![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/ca1f5558-efc2-4e68-8152-7f9e92a477e6)

### Association Response

Once the Association request is acknowledged, the AP examine each field of the request & verify they all match its own 802.11 parameters. In case of parameter mismatch, AP checks whether the difference is a blocking or not and based on that AP sends authentication response.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/c2a35e4c-7aa3-42fa-af39-2e871a60ac3b)

### The four way handshake 

* The AP sends a value to the Client. (This is not protected in any way).
* The client generates a key and sends back its own random value and as code to verify that value using the value that the AP sent.
* The AP generates a key and if needed sends back a group key and another verification code.
* The Client sends back a message to confirm everything is okay.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/9a28f460-2e5d-4e5a-a66e-b5fd08290655)

## Wi-Fi with WPA2 – Personal (As an outsider)

### Beacon Frame

Beacon frames are used by the access points (and stations in an IBSS) to communicate throughout the serviced area the characteristics of the connection offered to the cell members. This information used by clients trying to connect to the network as well as clients already associated to the BSS.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/13095bf1-9c88-4870-8d2e-2d695abc8282)

### Probe Request 

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/1d6b34db-782b-4d6b-80d7-7b454af84026)

### Probe Response

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/757a3842-39b8-433c-bcd2-c5a67a67d387)

### Acknowledgement

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/f1550a59-c388-47f0-927e-2fb6f8baf231)

### Client making HTTPS request using Web Browser

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/00279d16-e230-449d-ad67-868ba9e60958)



## Wi-Fi with WPA3 – Personal

WPA3 security also triumphs over WPA2 systems when it comes to open networks with an enhanced protection system. [WPA3 routers](https://www.netspotapp.com/hardware/wpa3-devices/#What_devices_support_WPA3) use Wi‑Fi CERTIFIED Enhanced Open, meaning that even when the devices connect to the WiFi router on an open network, there is strong encryption between the device and the router.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/1439cc7c-c4ba-4e42-93d1-2ed1ed1360e9)

Comparing with the WPA2 PCAP file, we could observe that instead of Beacon Frame, Probe Request, and Probe Response, in WPA3 there are Clear-to-Send, Request-to-Send, Acknowledgement, and Data involved in the 802.11 packets.

## Wi-Fi with WPA2 – Enterprise

Deploying WPA2-Enterprise requires a [RADIUS server](https://www.cloudradius.com/), which handles the task of authenticating network users access. The actual authentication process is based on the 802.1x policy and comes in several different systems labelled [EAP](https://www.securew2.com/solutions/eap-tls-authentication/). Because each device is authenticated before it connects, a personal, encrypted tunnel is effectively created between the device and the network.

### Beacon Frame

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/e04445b3-2764-43f4-b151-f003d3806cbc)

### Probe Response

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/3ab190c9-cab9-488e-8100-b13a18a11640)

### Acknowledgement

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/1d4847bf-c869-4aec-8e3f-39742382f0c9)


### Authentication

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/93dc70e6-f99b-42b9-9292-ef9dc0a7ac37)

### Request Identity

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/42b862b6-3c39-41cd-a400-6127445f25ad)

### Start

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/d580caa7-b438-48fa-bc38-41481317edfd)

### Four way handshake

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/111c0cbe-6fe3-4b8b-87b4-749e4168e232)



![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/764f288b-b280-4781-997d-d761fae5cdd3)

## Perform wardriving using Wigile (Mobile application) and record your observations on various technical and sensitive details related to Wi-Fi which are available public.


* We are able to see the latitude and longitude location of the Access Point.

* We are also able to see the Channel in which the Access Point is broadcasting the beacons.

* We are able to see the AuthMode and MAC address of the Access Point.

* The KML file was imported to Google Earth and the location of the different access points were seen in the map.

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/87488be4-c75b-4681-bd68-bf887a4ea720)
