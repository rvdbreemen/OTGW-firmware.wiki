*English: [[PIC firmware: what it is and how to update it|PIC-firmware]]*

# PIC-firmware: wat het is en hoe je het bijwerkt

🟡 **Knutselaar**

**Kort antwoord:** werkt je gateway, dan hoef je de PIC-firmware niet bij te werken. Doe het alleen als je een oplossing of functie uit de [changelog](https://otgw.tclcode.com/changelog.html) nodig hebt.

## Wat is de PIC?

De OpenTherm Gateway heeft twee "breinen":

- De **PIC**: een kleine chip die OpenTherm spreekt met je ketel en thermostaat. Hierop draait de firmware van Schelte Bron. De PIC verwerkt commando's als `TT=`, `CS=` en `GW=`.
- De **ESP** (Wemos D1 mini of NodeMCU): hierop draait *dit* project. Die geeft je de web UI, MQTT en de REST API.

Dit zijn twee losse stukken software. **Het flashen van de ESP-firmware werkt de PIC niet bij.** De PIC-firmware heeft een eigen versienummer.

## Welke PIC heb ik?

Er zijn twee chips:

| Chip | Gateway-firmware | Waar |
|---|---|---|
| PIC16F88 | 5.x of ouder (de ESP levert 5.8 mee, en 4.3 als extra bestand) | oudere borden |
| PIC16F1847 | 6.x (de ESP levert 6.8 mee) | nieuwere borden |

De ESP-firmware leidt de chip af uit het versienummer van de PIC-firmware. De web UI toont alleen hex-bestanden die bij jouw chip passen.

## Drie soorten PIC-firmware

| Firmware | Waarvoor |
|---|---|
| **gateway** | Normaal gebruik. Zit tussen thermostaat en ketel. Dit wil je. |
| **interface** | Voor experimenten. De OTGW werkt dan niet meer als gateway. Je stuurt zelf de ruwe OpenTherm-berichten (bijvoorbeeld `901B0A00`), dus je hebt een programma nodig dat dat doet. |
| **diagnose** | Tijdelijke testfirmware om hardwareproblemen te zoeken. |

De PIC bevat steeds **één** van deze drie. Flash je `diagnose` of `interface`, dan is `gateway` weg. Flash `gateway.hex` weer terug als je klaar bent.

## Welke versie staat erop?

Kies een manier:

- Open **Advanced > PIC firmware**. Bovenaan staan "PIC Device:", "PIC Type:" en "PIC Firmware Version:".
- Open **Advanced > Debug Information** en zoek "PIC Firmware Version" en "PIC Firmware Type".
- Stuur het commando `PR=A` (zie [[Commando's sturen naar de OTGW|NL-Commandos-sturen-naar-de-OTGW]]). De PIC antwoordt met de welkomsttekst, bijvoorbeeld `OpenTherm Gateway 6.8`.

## De PIC bijwerken via de web UI

De update heeft twee stappen: eerst **downloaden** naar de ESP, dan **flashen** naar de PIC.

1. Open **Advanced > PIC firmware**.
2. Kijk naar de melding bovenaan. Bij het openen controleert de pagina of er een nieuwe versie is. Is die er, dan staat er: "New PIC firmware available: X → Y. Click ↺ to download, then ↓ to flash."
3. Klik in de rij van het gewenste bestand (bijvoorbeeld `gateway.hex`) op het verversicoon ↺. De tooltip is "Update firmware from web". De ESP downloadt het bestand van otgw.tclcode.com en bewaart het in zijn bestandssysteem. De PIC verandert nog niet.
4. Controleer dat de versie in de rij nu de nieuwe is.
5. Klik in dezelfde rij op het installeericoon ↓. De tooltip is "Install firmware onto pic".
6. Wacht. De pagina toont "Flashing ... : N%" en daarna "Successfully flashed to ...". Haal de stroom er niet af tijdens het flashen.

Goed om te weten:

- De download gaat over gewone HTTP. Doe dit dus alleen op je eigen netwerk.
- De ESP bevat al een set hex-bestanden. Stap 3 is alleen nodig voor een nieuwere versie.
- "Could not check for updates" betekent dat de controle mislukte. Meestal kon de ESP otgw.tclcode.com niet bereiken. Je ziet de melding ook als de ESP niet weet welke PIC hij heeft.

## Diagnose-firmware

Sinds firmware 1.7.6 heeft de web UI een **Diagnose**-pagina. Die staat alleen in het menu Advanced als op de PIC de `diagnose`-firmware draait.

1. Flash `diagnose.hex` op **Advanced > PIC firmware**.
2. Open **Advanced > Diagnose**. De pagina opent de eerste keer vanzelf.
3. Typ een testnummer in het veld en druk op Enter (of klik op Send).
4. [De diagnosepagina van Schelte](https://otgw.tclcode.com/diagnose.html) legt elke test uit. Kort: test 1 tot en met 3 lopen door tot je in een leeg veld op Enter drukt. Test 5 vraagt om een referentiespanning. Test 4 heeft een lus tussen de twee interfaces nodig en onderbreekt het verkeer tussen thermostaat en ketel.
5. Ben je klaar? Ga terug naar **Advanced > PIC firmware** en flash `gateway.hex`. De Diagnose-pagina verdwijnt zodra de gateway-firmware weer wordt herkend.

## Als het flashen mislukt

Na een mislukte flash reageert de PIC misschien niet meer op de ESP. De oplossing is de gateway-firmware terugzetten:

1. Open **Advanced > PIC firmware**.
2. Flash `gateway.hex` opnieuw met het installeericoon ↓.

Dit werkt alleen zolang de ESP nog weet welke PIC je hebt. Weet de ESP dat niet meer (bijvoorbeeld na een herstart), dan toont hij "no pic found" en kan hij het juiste bestand niet kiezen. Gebeurt dat, of mislukt de flash opnieuw? Vraag dan om hulp (zie [[Debuggen en hulp vragen|NL-Hoe-de-OTGW-firmware-te-debuggen]]). Vertel welke PIC-firmware je eerder had en wat de pagina toonde.

## Bijwerken met OTmonitor (alternatief)

OTmonitor kan de PIC ook flashen (File > Firmware upgrade), maar dat is riskanter:

- Gebruik een **stabiele** verbinding. Valt de wifi weg tijdens het flashen, dan kan de PIC beschadigd raken.
- Het veiligst is USB met de Wemos **van het bord gehaald**. De Wemos kan commando's sturen die het flashen verstoren.

Voor de meeste mensen is de web UI de betere keuze. Zie ook [[Gebruik met OTmonitor|NL-Hoe-te-gebruiken-met-OTmonitor]].

## Meer informatie

- Gids in de repo: [PIC_FIRMWARE_NL.md](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/guides/PIC_FIRMWARE_NL.md). De menunamen in die gids wijken iets af van de huidige web UI. Volg dus de stappen op deze pagina.
- Pagina's van Schelte Bron: [firmware](https://otgw.tclcode.com/firmware.html), [changelog](https://otgw.tclcode.com/changelog.html), [download](https://otgw.tclcode.com/download.html), [diagnose](https://otgw.tclcode.com/diagnose.html).
