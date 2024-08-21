# TCP/IP-verkot

Nykyisin lähes kaikki tietoverkot toimivat **TCP/IP**-protokollan varassa. Se on lyhenne sanoista **Transmission Control Protocol / Internet Protocol**. Liikenne internetissä liikkuu IP-osoitteen perusteella. Käyttäjät eivät kuitenkaan kirjoita osoittetia suoraan, vaan käyttävät koneiden nimiä. Yleensä nimi selviää hakukonetta kuten Googlea tai Bingiä käyttämällä. **DNS-palvelu (Domain Name Service)** vaihtaa nimen siitä vastaavaksi IP-osoitteeksi.

## IP-osoitteet
Nykyisin käytetään rinnan kahta eilaista IP-osoitejärjestelmää **IPv6** ja **IPv4**.
Ipv6 on uudempi standardi, jossa osoitten pituus 128 bittiä, josta 48 bittiä on koneen verkkokortin osoitetta. Pääosa järjestelmistä kuitenkin käyttää edelleen vanhaa 32 bittistä IPv4 standardia. Siinä IP-osoite on ns. looginen osoite, jonka käyttäjä tai koneen asentaja määrittelee koneelle. Sen lisäksi määritellaan ns. **verkkopeite** eli **maski**, joka kertoo, mitkä bitit osoitteesta kuuluvat verkon osoitteeseen ja mitkä ovat koneen osoitetta verkon sisällä. Lisäksi tarvitaan vielä erillinen fyysinen osoite, jota kutsutaan **MAC-osoitteeksi** (Media Access Control)

##Luokan A253 koneen asetukset

```shell
Windows IP Configuration

   Host Name . . . . . . . . . . . . : A253-08
   Primary Dns Suffix  . . . . . . . : starasoft.intra
   Node Type . . . . . . . . . . . . : Hybrid
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No
   DNS Suffix Search List. . . . . . : starasoft.intra

Ethernet adapter vEthernet (NAT):

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Hyper-V Virtual Ethernet Adapter #2
   Physical Address. . . . . . . . . : 00-15-5D-FD-6C-00
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::58e4:ed6f:976f:4ba1%16(Preferred)
   Autoconfiguration IPv4 Address. . : 169.254.152.197(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.0.0
   Default Gateway . . . . . . . . . :
   DHCPv6 IAID . . . . . . . . . . . : 536876381
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-2D-E1-36-17-84-A9-3E-8C-24-26
   NetBIOS over Tcpip. . . . . . . . : Enabled

Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . : starasoft.intra
   Description . . . . . . . . . . . : Intel(R) Ethernet Connection (7) I219-LM
   Physical Address. . . . . . . . . : 84-A9-3E-8C-24-26
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::bb36:7e3:94c7:56a3%12(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.253.108(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Friday, 16 August 2024 10.40.32
   Lease Expires . . . . . . . . . . : Wednesday, 28 August 2024 10.41.17
   Default Gateway . . . . . . . . . : 192.168.253.1
   DHCP Server . . . . . . . . . . . : 10.66.0.2
   DHCPv6 IAID . . . . . . . . . . . : 109357374
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-2D-E1-36-17-84-A9-3E-8C-24-26
   DNS Servers . . . . . . . . . . . : 10.66.0.2
                                       10.66.0.3
   NetBIOS over Tcpip. . . . . . . . : Enabled

Ethernet adapter vEthernet (Default Switch):

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Hyper-V Virtual Ethernet Adapter
   Physical Address. . . . . . . . . : 00-15-5D-23-07-00
   DHCP Enabled. . . . . . . . . . . : No
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::718c:fae9:4fa6:2b36%19(Preferred)
   IPv4 Address. . . . . . . . . . . : 172.31.48.1(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.240.0
   Default Gateway . . . . . . . . . :
   DHCPv6 IAID . . . . . . . . . . . : 318772573
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-2D-E1-36-17-84-A9-3E-8C-24-26
   NetBIOS over Tcpip. . . . . . . . : Enabled
PS C:\Users\KemppainenNiko>
```

![Luokanverkko](https://github.com/user-attachments/assets/5f517ea0-ce50-44e6-ac8c-9b2a250326bc)
