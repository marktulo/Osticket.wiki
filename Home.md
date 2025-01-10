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



