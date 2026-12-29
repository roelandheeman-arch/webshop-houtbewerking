# Werkafspraken

- Leg in het Nederlands en in gewone taal uit wat er gedaan is. Ik ben geen programmeur.
- Schrijf commitberichten en pull requests ook in het Nederlands.
- Gebruik alleen gewone HTML, CSS en JavaScript, zonder frameworks, zonder installaties en zonder build-stap.
- Zet voorlopig alles in `index.html`.
- Verander alleen wat gevraagd wordt. Bij twijfel eerst vragen.
- De app staat online via Vercel. Elke wijziging moet daar zonder extra instellingen werken.
- Verander verder niets aan de andere bestanden.

---

# Plan: Houtbewerking Guido Heeman

## Idee
Een website waarop Guido Heeman zijn houtsnijwerken toont met foto en prijs, zodat kopers een stuk kunnen reserveren en bij hem ophalen. Hij verkoopt als hobby, jij beheert de site samen met hem.

## Gebruikers en rollen
- Toestel: gsm en computer.
- **Bezoeker**: ziet het verhaal en de etalage.
- **Koper**: logt in met Google (anders met e-mail en wachtwoord), reserveert stukken, ziet en annuleert zijn eigen reserveringen, kan zijn gegevens zelf wissen.
- **Beheerder** (jij en je vader): logt in met een eigen login, voegt voorwerpen toe en verwijdert ze, past prijzen en aantallen aan, geeft aan of een stuk uniek is, ziet alle reserveringen en wie ze plaatste, wijzigt de status.

## Ambitie
- Hobby van je vader, kleine verkoop, ophalen ter plaatse, geen btw.
- Betalen gebeurt per overschrijving. Stripe en winkelmandje komen later.
- Kosten: domeinnaam en e-mailverzending. Jij doet het onderhoud.

## Versie 1 (moet)
- Etalage: verhaal van Guido met hoofdfoto, werkwijze, en de voorwerpen met foto, prijs en beschikbaar aantal.
- Inloggen: kopers via Google of e-mail en wachtwoord, beheerders met eigen login.
- Beheer van voorwerpen: foto uploaden, prijs en aantal instellen, uniek stuk aanduiden, verwijderen.
- Reserveren: klik op een foto om te reserveren, het aantal gaat met één omlaag. Koper ziet en annuleert zijn eigen reserveringen.
- Bestellingenoverzicht voor de beheerder, met e-mail naar de beheerder bij een nieuwe reservering en een bevestiging naar de koper met rekeningnummer en afhaalinfo.

## Zou mooi zijn
- Een werkwijze-pagina met meer foto's.
- Zoeken of filteren in de etalage.

## Later (parkeerlijst)
- Winkelmandje en betalen met Stripe (*moeilijk later, vraagt nu al aparte bestellijnen*).
- Een bericht sturen naar de houtbewerker.
- Beheerder bekijkt gegevens van gebruikers.
- Meerdere talen (*moeilijk later*).

## Nooit
- Gebruikers zien nooit de gegevens van andere gebruikers.
- De site toont geen gegevens van beheerders of kopers aan bezoekers.
- Geen adressen of kaartgegevens bewaren.
- Geen geheime sleutels in de code of op GitHub.

## Gegevens
- **Voorwerp**: naam (verplicht), foto (verplicht), prijs (verplicht), aantal (verplicht), uniek stuk ja of nee, opmerking (niet verplicht).
- **Koper**: e-mailadres (verplicht), naam (verplicht), inlogmethode. Eigenaar is de koper zelf.
- **Bestelling**: hoort bij één koper en één voorwerp, met aantal, datum en status. Status: gereserveerd, betaald, opgehaald, geannuleerd. Bij annuleren komt het aantal terug in de etalage.
- **Opmerking van koper**: hoort bij een bestelling (niet verplicht).
- **Bewaartermijn**: oude bestellingen verdwijnen na een jaar. Een koper kan zijn account en gegevens zelf wissen.
- Beheerders zijn aparte accounts met een rol "beheerder".

## Schermen en gebruikersverhalen
- Als bezoeker wil ik het verhaal en de stukken van Guido zien, zodat ik weet wat hij maakt.
- Als koper wil ik een stuk reserveren, zodat ik het kan ophalen.
- Als koper wil ik mijn reserveringen zien en annuleren, zodat ik zelf kan beslissen.
- Als beheerder wil ik foto's, prijzen en aantallen beheren, zodat de etalage klopt.
- Als beheerder wil ik zien wie wat reserveerde en de status wijzigen, zodat ik de verkoop opvolg.
- Schermen: startpagina met verhaal en hoofdfoto, werkwijze, etalage, inloggen, mijn reserveringen, beheer van voorwerpen, bestellingenoverzicht, privacyverklaring.

## Huisstijl
- Sfeer: warm, ambachtelijk, rustig.
- Toon: "je". Lettertype: Arial.
- Kleuren: achtergrond Linnen `#F9F6F0` (60%), tekst en footer Espresso `#2C2621` (30%), steunkleur Zacht zand `#E6DCD0` voor secties, bijschriften `#63584E`.
- Knoppen: terracotta `#B5651D` met witte tekst `#FFFFFF`, hover `#965114`.
- Secties wisselen af tussen Linnen en Zacht zand voor ritme.

## Tools
Claude Code, GitHub, Vercel, Supabase, Anthropic API (de API is hier niet nodig). Voor de e-mails komt een mailservice met gratis plan, en een domeinnaam.

## Aandachtspunten en risico's
- Te weinig bekendheid: de site wordt weinig bekeken. Deel hem via familie, vrienden en lokale groepen.
- Twee kopers kunnen tegelijk het laatste stuk reserveren: het aantal moet bij het reserveren gecontroleerd worden.
- Niet-betaalde reserveringen blokkeren stukken: annuleren moet makkelijk zijn, eventueel een vervaldatum.
- Privacy (AVG): zo weinig mogelijk bewaren, een privacyverklaring op de site, gegevens nooit zichtbaar voor anderen.
- Verkopen: regelmatig verkopen als hobby kan fiscale of wettelijke gevolgen hebben. Laat dit controleren bij een erkende instantie, ik geef hier geen juridisch advies.
- Geheime sleutels (database, mail, Google login) horen nooit in de code.
- Afhankelijk van gratis plannen: weet wat de diensten kosten als de limiet op is.
- Test ook op een gsm en laat iemand anders proberen.

## Open vragen
- Kiezen van de mailservice en de domeinnaam.
- Wat bevat de afhaalinfo precies (adres, uren)? Dit hoort in de bevestigingsmail.
- Vervalt een reservering automatisch na enkele dagen als ze niet betaald is?
- Is de verkoop als hobby juridisch en fiscaal in orde? Informeer je hierover.
