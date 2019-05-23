Projektplan

1. Projektbeskrivning
Projektet är en webbshop med en databas och produkter. Om jag hinner så ska jag lägga till ett inloggningssystem med användare och hashade lösenord och en MVC arkitektur.
2. Vyer (sidor)
 * Skapa konto/Logga in
 * Sida med produkter
 * Kundvagn
 * Fake betalsida
3. Funktionalitet (med sekvensdiagram)
4. Arkitektur (Beskriv filer och mappar)
* app.rb
 * Filen med all ruby.
* thank.slim
 * En tacksida man leds till efter att man gjort ett köp.
* skapa.slim
 * En sida där man skapar användare.
* layout.slim
 * Sidan med all layout som inloggningsrutan och "yield" funktionen.
* kundvagn.slim
 * Där alla produkter man lagt till visas, även en köpfunktion.
* index.slim
 * Startsidan med alla produkter.
* error.slim
 * En errorsida för när man skivit fel anvädarnamn eller lösenord.
5. (Databas med ER-diagram)
![](https://i.ibb.co/02FvN8C/webbshop-diagram.png)