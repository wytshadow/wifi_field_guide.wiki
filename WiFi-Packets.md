## WiFi Packets

### Terms
BSSID: MAC address of access point (AA:BB:CC:DD:EE:FF)  
ESSID: Name of WiFi Network (Bob's WiFi)   
Client: Device connecting to WiFi Network  
Source == Transmitter  
Destination == Receiver  
TX = Transmit  
RX = Receive

### Beacon Frame
Message from access point containing information about the network including ESSID, BSSID, Authentication, Encryption, Supported Rates, etc.

wireshark/tshark filter: 
> wlan.fc.type_subtype eq 8 
 


Screenshot of Beacon Frame in wireshark

![](https://github.com/wytshadow/wifi_field_guide/blob/master/images/wctfBeaconFrame.png)


### Probe Request
Message sent from client to access points looking for previously connected networks. Contains ESSID.

wireshark/tshark filter: 
> wlan.fc.type_subtype eq 4
  

Screenshot of Probe Request in wireshark

![](https://github.com/wytshadow/wifi_field_guide/blob/master/images/wctfProbeRequest.png)

### Probe Response
Message from access point to client in response to probe request. Contains all information in Beacon Frame. This is how hidden networks become unhidden.
  
wireshark/tshark filter: 
> wlan.fc.type_subtype eq 5
  

Screenshot of Probe Response in wireshark

![](https://github.com/wytshadow/wifi_field_guide/blob/master/images/wctfProbeResponse.png)

### Deauthentication Frame
Message from access point to client telling it to deauthenticate and disconnect.

wireshark/tshark filter: 
> wlan.fc.type_subtype eq 12
    
Screenshot of Deauth Frame in wireshark

![](https://github.com/wytshadow/wifi_field_guide/blob/master/images/wctfDeauthFrame.png)

### EAPoL
4-way handshake
  
wireshark/tshark filter: 
> eapol

Screenshot of 4-way handshake in wireshark

![](https://github.com/wytshadow/wifi_field_guide/blob/master/images/wctf4wayHandshake.png)

### EAP
Enterprise authentication
  
wireshark/tshark filter: 
> eap

Screenshot of Auth Request in wireshark

![](https://github.com/wytshadow/wifi_field_guide/blob/master/images/wctfEapAuth.png)