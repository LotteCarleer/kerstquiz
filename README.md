# Het Laatste Pakje 🎄

Een live kerstquiz voor de familie. De quiz staat op de computer (of de tv) en iedereen speelt mee op zijn eigen telefoon.

## Zo speel je
1. Open de quiz op de computer, bijvoorbeeld `https://<jouw-naam>.github.io/het-laatste-pakje/`.
2. Op het grote scherm staan een **QR-code** en een **speelcode van 4 letters**.
3. Iedereen scant de QR-code met zijn telefoon. Wie dat niet kan, surft naar hetzelfde adres en vult de speelcode in.
4. Iedereen vult zijn naam in en kiest de kleur van zijn kerstbal. De kerstballen verschijnen in de boom.
5. Klik op **Naar de adventskalender** en de quiz begint.
6. Zodra iedereen heeft geantwoord, springt het scherm vanzelf naar **Iedereen heeft geantwoord!**. Het antwoord verschijnt pas als je op **Toon antwoord** klikt. Wacht je niet op iedereen, klik dan op **Antwoorden binnen →**.

De speelcode blijft dezelfde als je de pagina herlaadt. De telefoons verbinden dan vanzelf opnieuw.

## Op GitHub Pages zetten
1. Maak een nieuwe repository, bijvoorbeeld `het-laatste-pakje`.
2. Upload `index.html` (en deze README).
3. Ga naar **Settings → Pages**, kies **Deploy from a branch**, branch `main` en map `/ (root)`, en klik **Save**.
4. Na een minuutje staat de quiz op `https://<jouw-naam>.github.io/het-laatste-pakje/`.

## Antwoorden
- Je kiest je antwoord en tikt op **Verstuur**. Daarna kan je het niet meer wijzigen. Bij het sneeuwbalgevecht telt meteen de eerste tik.
- Je telefoon toont "✓ Het grote scherm heeft je antwoord" zodra het aangekomen is. Tot dan stuurt hij het vanzelf opnieuw.
- Kleine tikfouten, dezelfde klank en Engelse of Nederlandse titels worden goedgekeurd. Woorden die er niet op lijken niet. Op het grote scherm kan je bij het antwoord een antwoord aantikken om het toch goed of fout te keuren.

## Muziek bij "Ouder of nieuwer?"
Ga op de computer naar **Instellingen** en kies per liedje een eigen mp3 of m4a, met een starttijd. Bij de vraag speelt 15 seconden af. De bestanden blijven enkel op die computer.

## Rondes (achter de deurtjes 17 tot 24)
17. **Wat zit er in het pakje?** Het inpakpapier scheurt stukje voor stukje open.
18. **Letterstorm:** de letters van een kerstwoord waaien door elkaar en vriezen één voor één vast.
19. **Kerstklanken:** de bellen spelen het begin van een kerstlied. Zet het geluid aan!
20. **Sneeuwbalgevecht:** je gooit maar één keer, en de snelste juiste sneeuwbal wint.
21. **Ouder of nieuwer?** Kersthits op de draaitafel.
22. **De kerstmarkt:** wie hoort er niet bij aan de slinger?
23. **Op volgorde!** Tik vier kaartjes in de juiste volgorde.
24. **Het laatste pakje:** de slotvraag, waarna het pakje opengaat.

## Bediening (grote scherm)
- `→` of spatie: verder
- `←`: terug
- `h`: volgende hint
- `p`: melodie of liedje opnieuw afspelen

## Goed om te weten
- De telefoons verbinden rechtstreeks met de computer via [PeerJS](https://peerjs.com). Daarvoor is internet nodig. Er zijn geen accounts nodig.
- Thuis op hetzelfde wifi-netwerk werkt dat het best. Met mobiele data werkt het meestal ook.
- Laat de computer niet in slaapstand gaan tijdens de quiz.
- Binnen Claude (als artifact) gebruikt de quiz de eigen verbinding van Claude en verschijnt er geen QR-code.
