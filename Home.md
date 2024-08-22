# TCP/IP-verkot

Nykyisin lähes kaikki tietoverkot toimivat **TCP/IP**-protokollan varassa. Se on lyhenne sanoista **Transmission Control Protocol / Internet Protocol**. Liikenne internetissä liikkuu IP-osoitteen perusteella. Käyttäjät eivät kuitenkaan kirjoita osoittetia suoraan, vaan käyttävät koneiden nimiä. Yleensä nimi selviää hakukonetta kuten Googlea tai Bingiä käyttämällä. **DNS-palvelu (Domain Name Service)** vaihtaa nimen siitä vastaavaksi IP-osoitteeksi.

## IP-osoitteet
Nykyisin käytetään rinnan kahta eilaista IP-osoitejärjestelmää **IPv6** ja **IPv4**.
Ipv6 on uudempi standardi, jossa osoitten pituus 128 bittiä, josta 48 bittiä on koneen verkkokortin osoitetta. Pääosa järjestelmistä kuitenkin käyttää edelleen vanhaa 32 bittistä IPv4 standardia. Siinä IP-osoite on ns. looginen osoite, jonka käyttäjä tai koneen asentaja määrittelee koneelle. Sen lisäksi määritellaan ns. **verkkopeite** eli **maski**, joka kertoo, mitkä bitit osoitteesta kuuluvat verkon osoitteeseen ja mitkä ovat koneen osoitetta verkon sisällä. Lisäksi tarvitaan vielä erillinen fyysinen osoite, jota kutsutaan **MAC-osoitteeksi** (Media Access Control)

##Luokan A253 koneen asetukset:
`ipconfig /all`-komennolla katsottuna koneen verkkoasetukset ovat seuraavat:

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

##Ipv4-osoitteet
IPv4 osoitteessa on 32 bittiä. Osoite koostuu koneosasta (host) ja verkko-osasta (network). Teoriassa vorkko-osassa voi olla 1-31 bittiä, mutta käytännössä raja yleensä vedetään 8 bitin välein, jolloin puhutaan ##luokallisista"" (class based) osoitteista. Reitittimisä ja operaattoiden asiaksverkoissa käytetään yleensä **luokattomia** (Classless Inter Domain Routing, CIDR) osoitteita, joissa maski määritellään tarpeen mukaan.

### Luokalliset IP-osoitteet
| Luokka | Bittimaski | Desimaalimaski | Osoitealue |
|---|---|---|---|
A | /8 | 255.0.0.0 | 0.0.0.0 - 127.255.255.255 | 16milj.
B | /16 | 255.255.0.0 | 128.0.0.0 - 191.255.255.255 | 65 536
C | /24 | 255.255.255.0 | 192.0.0.0 - 233.255.255.255 | 256

Näiden lisäksi on myös D- ja E-luokka. Ne eivät kuitenkaan ota kantaa verkkobittien määrään. D-luokka on ryhmäosoitteita varten (multicast group.) Osoitteen alkuosa (ensinmmäinen oktetti) on väliltä 224-239. E-luokka (Experimental) on tarkoitettu tilapäiseen käyttöön, kun kehitetään uusia protokollia.

### Luokattomat osoitteet
Luokallisia osoitteita käytettäessä konemäärät ovat joko liian suuria tia liian pieniä. Suuret osoitesarjat (A- ja B-luokat) voidaan jakaa pienempiin osiin, jolloin puhutaan aliverkottamisesta (subnetting) tai pieniä osoitesarjoja voi yhdistää suuremmaksi verkoksi yliverkottamalla (supernetting)

Esimerkiksi jaetaan A-luokka kahdeksi n. 8 miljoonan koneen verkoksi

Alkuperäinen A-luokka `10.0.0.0/8` 16 miljoonaa konetta. Desimaalimaski on 255.0.0.0 /255 on binäärilukuna 11111111
eli 8kpl 1-bittejä.

Jaetaan verkko kahtia lisäämällä maskiin 1 bitti `1.0.0.0/9` ja iisu desimaalimaski on ´255.128.0.0`

`11111111 00000000 00000000 00000000` on 8 bitin maski ja desimaaliesityksenä `255.0.0.0`
`11111111 10000000 00000000 00000000` on 9 bitin maski ja se desimaalimaskina 255.128.0.0`

> :bulb: Oktetti tarkoittaa 8 bitin ryhmää. Tietoliikenteessä ei käytetä termiä tavu, koska tavu voi olla myös lyhyempi tai pidempi. Oktetti, jossa kaikki bitit ovat 1-bittejä on desimaalilukuna 255. Jos kaikki bitit ovat 0:a desimaaliarvo on 0.

| Painoarvo | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
2:n potenssi | 2^7^ | 2^6^ | 2^5^ | 2^4^ | 2^3^ | 2^2^ | 2^1^ | 2^0^
Desimaaliluku | 128 | 64  32 | 16 | 8 | 4 | 2 | 1 | 0
Bittikuvio | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
Tulo | 128 | 0 | 0 | 16 | 0 | 0 | 0 | 1 |

Tämän jälkeen tulost lasketaan yhteen `128 + 16 + 1= 145`

Peitteessä 1-bittien ketjun pitää olla katkeamaton. Jos siinä on 0-bittejä 1-bittien välissä, peite on virheellinen.
Viimeinen oktetti ei koskaa voi olla pariton eli ensimmäisen 0:n jälkee saa tulla vain 0-bittejä.

| Painoarvo | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
2:n potenssi | 2^7^ | 2^6^ | 2^5^ | 2^4^ | 2^3^ | 2^2^ | 2^1^ | 2^0^
Peitteen arvo | 128 | 64  32 | 16 | 8 | 4 | 2 | 1 

