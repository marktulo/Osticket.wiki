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

![image](https://github.com/user-attachments/assets/c36ce8e8-43c5-40be-8733-ebebdb0a3319)

Nimetään virtuaalikone (1) valitaan tallennus hakemisto (2) ja painetaan Next-painiketta (3).

![mmc_ZyKHOKaDYt](https://github.com/user-attachments/assets/a56ab068-20e5-4417-9f07-8f172b6a35f4)

Nykyaikaiset käyttöjärjestelmät kannattaa määritellä 2. sukupolven virtuaalikoneiksi (Generation 2).

![mmc_pkI5YSxavo](https://github.com/user-attachments/assets/809fd637-987b-42b5-85e0-6e69eb529cb3)

Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetaan dynaaminen muistin kasvatus. Tarkista aina asennettavan järjestelmän dokumentaatiosta minimivaatimukset tai suositukset.

![mmc_rkluZ453CF](https://github.com/user-attachments/assets/e889a7cf-8ae5-448e-ae76-7db6d5ed9996)

Valitaan tarkoitukseen soveltuva virtuaalikytkin. `Bridged`verkko mahdollistaa virtuaalikoneen kytkemisen suoraan todelliseen lähiverkkoon. Virtuaalikoneelle on silloin annettava oikeassa verkossa toimivat IP-asetukset. `NatSwitch` mahdollistaa sen, että virtuaalikoneella on jokin muu kuin oikean verkon IP-osoite. Kun kone liikennöi Internettiin, sen IP-osoitteen tilalle annetaan oikean koneen IP-osoite. `Default Switch`-asetusta voi kokeilla, mikäli `NatSwitch`-asetuksella ei saa yhteyttä Internettiin.

![image](https://github.com/user-attachments/assets/e3a1c347-8441-4628-9654-0e8bbf4c7b16)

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

