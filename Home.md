# OSTicket-sovellus

_OSTicket on palvelupyyntöjen hallintaa tarkoitettu avoimen lähdekoodin sovellus. Se asennetaan Linux-virtuaalikoneeseen._

# Hyper-V virtuaalikone
Palvelupyyntöjen hallintajärjestelmä asennetaan **Debian 12**-virtuaalikoneeseen. Hyper-V-koneen asetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
RAM | 4 GB
CPU / ydin | 3 kpl
Levytila | 20 GB
Verkkoliitäntä | NatSwitch
Secure Boot | Microsoft UEFI Certificate Authority
Kiintolevy | Helpdesk.vhdx
DVD-asema | `M:\lnx\Debian\debian-12.7.0-amd64-netinst.iso`

![image](https://github.com/user-attachments/assets/45da9b22-d073-4b62-abae-af59df256c1a)

Nimetään virtuaalikone (1) valitaan tallennus hakemisto (2) ja painetaan Next-painiketta (3).

![image](https://github.com/user-attachments/assets/e74bc4ab-81df-4504-ad9e-4ba7db6122a6)

Nykyaikaiset käyttöjärjestelmät kannattaa määritellä 2. sukupolven virtuaalikoneiksi (Generation 2).

![image](https://github.com/user-attachments/assets/66678e71-4e72-49e6-9753-e63ad994dd29)

Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetaan dynaaminen muistin kasvatus. Tarkista aina asennettavan järjestelmän dokumentaatiosta minimivaatimukset tai suositukset.

![image](https://github.com/user-attachments/assets/53dba420-d2a4-45a9-8549-6dd3868ffb3b)

Valitaan tarkoitukseen soveltuva virtuaalikytkin. `Bridged`verkko mahdollistaa virtuaalikoneen kytkemisen suoraan todelliseen lähiverkkoon. Virtuaalikoneelle on silloin annettava oikeassa verkossa toimivat IP-asetukset. `NatSwitch` mahdollistaa sen, että virtuaalikoneella on jokin muu kuin oikean verkon IP-osoite. Kun kone liikennöi Internettiin, sen IP-osoitteen tilalle annetaan oikean koneen IP-osoite. `Default Switch`-asetusta voi kokeilla, mikäli `NatSwitch`-asetuksella ei saa yhteyttä Internettiin.

![image](https://github.com/user-attachments/assets/9b47f837-d401-44d6-9361-47ca90006fff)

Virtuaalikoneelle määritellään kiintolevy, joka voidaan luoda samalla kuin virtuaalikone (1) tai virtuaalikone voi käyttää aiemmin luotua levyä (2) tai se voidaan luoda myöhemmin (3).

> :warning: Oletuksena kiintolevyn koko on 127 GB, levyn koko OSTicketille voi olla esim. 20 GB.

![image](https://github.com/user-attachments/assets/af80adac-e251-4028-86e1-6ac21165b80f)

Lopuksi määritellään, mistä virtuaalikoneen käyttöjärjestelmän asennusmedia löytyy. Usein on järkevää valita myöhemmin tapahtuva asennus (1). Assennuksen voi tehdä myös oikealta DVD-asemalta tai ISO-tiedostosta (2), levykkeeltä (3) tai verkon asennuspalvelimelta (4).

```
Name: HelpDeskMV
Generation: Generation 2
Memory: 4096 MB
Network: NatSwitch
Hard Disk: D:\Hyper-v\HelpDeskMV.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed at a later time
```
## Asetusten korjaaminen

![image](https://github.com/user-attachments/assets/fe4d6fb4-063e-415c-ada8-c5861ae3aad6)

![image](https://github.com/user-attachments/assets/adbb2a4a-11b9-4b58-91bc-d1bfdfe04ec6)

> :warning: DVD-asema ei toimi, jos asennusmedia lisätään jälkikäteen. Valitse siis asennusmedian sijainti luontivaiheessa. DVD-aseman toimimattomuus johtuu siitä, että käynnistysjärjestys asettaa verkkokäynnistyksen (PreBoot Execution Environment PXE) ensimmäiseksi laitteeksi, josta käyttöjärjestelmää etsitään. Sille ei ole määritelty aikakatkaisua (timeout), joten virtuaalikoneen käynnistyminen jumittuu tähän vaiheeseen. `Firmware`-kuvakkeen avulla voi avata ikkunan, jossa DVD-asema saadaan siirrettyä ennen verkkokorttia, jolloin käynnistys onnistuu.

![image](https://github.com/user-attachments/assets/3f20303e-6e15-4328-a576-4f55d36b2368)

Valitse `Firmware` (1), DVD-asema (2) ja siirrä se verkkokortin yläpuolelle (3).







