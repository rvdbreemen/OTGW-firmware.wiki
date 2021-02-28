Op de instellingen pagina, kan je de instellingen doen van de firmware, zoals de hostnaam, de MQTT instellingen, NTP instellingen en blueled om te koppelen met de MQTT broker.

![Settings page](https://github.com/rvdbreemen/OTGW-firmware/blob/main/docs/OTGW-settings.png)

1. De standaard instellingen van de OTGW kunnen eenvoudig aangepast worden via het webinterface. 
1. De MQTT instellingen kunnen hier aangepast worden, zoals: MTTQ broker adres (via een naam of een IP adres), de MQTT poort kan je aanpassen (standaard: 1883), gebruikernaam/wachtwoord, het top topic en de MQTT Discovery prefix voor de firmware. 
1. De NTP functie in/uitschakelen en de timezone kan hier worden aangepast. 
1. Na het aanpassen van instellingen klik op de [SAVE] knop, de instellingen worden dan opgeslagen. 
1. In de meeste gevallen is het opslaan voldoende. Bij twijfel, even op de [RESET] knop van de NodeMCU drukken. 

Als je terug gaat via [BACK] of je gaat naar [http://otgw.local](http://otgw.local) dan zou je het het vertrouwde OpenTherm webui om je ketel en thermostaat te monitoren in realtime!

# Kan ik de MQTT integratie uitschakelen?
Ja, het MQTT integratie kan je uitschakelen middels de "enable MQTT" vinkje.


