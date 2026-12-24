# Werftour Studio

Gratis app om zelf virtuele werfbezoeken te maken voor het bouwkundig onderwijs. Alles werkt in de browser, op pc, gsm en de Meta Quest.

**Open de app:** https://ind-ing-bouwkunde-vr.github.io/Werftour/

## Drie modi

| Modus | Wat je maakt |
|---|---|
| **360°-rondleiding** | Eigen 360°-foto's (Insta360 Studio, JPG 2:1) met icoontjes en een begeleide rondleiding met gesproken uitleg. |
| **360°-video** | Een begeleid werf- of bedrijfsbezoek op video (mp4, H.264). Icoontjes verschijnen op een gekozen tijdstip; vragen pauzeren de video. |
| **BIM-model** | Een IFC-export uit Revit (IFC 2x3 of IFC4) om op ware schaal in rond te lopen. Klik op bouwdelen voor de BIM-gegevens. |

Soorten icoontjes: info (tekst, foto of plan), vraag (meerkeuze), ga naar (ander standpunt), audio, video, document (PDF) en website.

## Gebruik

1. Open de app en kies op het startscherm onder **Nieuw project** wat je wil maken, of open eerst iets onder **Voorbeelden**.
2. Voeg je foto's, video's of IFC-bestand toe (kiezen of slepen).
3. Klik in het beeld om een icoontje te plaatsen en vul de tekst in.
4. Klik op **Exporteren**:
   - rondleiding en BIM-model: één `.html`-bestand;
   - 360°-video: een `.zip` met `index.html` en de map `videos`.
5. Het geëxporteerde bestand is tegelijk de viewer voor studenten en je back-up. Verder bewerken kan via **Bestand openen…** op het startscherm.

## Vragen: hoe zeker ben je?

Bij een vraag kiest de student een antwoord en duidt hij of zij aan hoe zeker het is: **Gok**, **Twijfel** of **Zeker**. Daarna verschijnen het juiste antwoord en de uitleg. Vragen die fout waren of waarbij de student twijfelde, komen terug via **Herhaal vragen**. Het eerste antwoord telt voor de score. In een samen-les ziet de docent per student ook hoeveel antwoorden zeker maar fout waren.

Je projecten worden automatisch in je eigen browser bewaard (IndexedDB). Er gaat niets naar een server. Exporteer daarom regelmatig.

## Op de Meta Quest: tour versturen met een QR-code

De laptop is de werkplek, de Quest is alleen de viewer. Op de Quest kan je niets bewerken.

**Eenmalig op de Quest:** open in de browser van de Quest
**https://ind-ing-bouwkunde-vr.github.io/Werftour/?quest** en zet die pagina bij je bladwijzers
(of installeer hem als app via het browsermenu).

**Elke keer:**

1. Open je tour op de laptop en klik bovenaan op **Naar Quest**. Je ziet een QR-code en een code van 6 tekens (bv. `K7P 3QX`).
2. Op de Quest: scan de QR-code met de camera van de bril, of open de bladwijzer en typ de code.
3. De tour komt rechtstreeks van de laptop naar de bril (niet via een server) en wordt op de bril bewaard.
4. Tik op **▶ Start in VR** of **Start in VR met rondleiding**.

Daarna heb je de laptop niet meer nodig: de tour blijft onder *Op deze bril* staan, ook zonder internet.
Meerdere brillen tegelijk kan: laat het venster op de laptop open tot elke bril *klaar ✓* toont.
Heb je de tour aangepast? Stuur hem gewoon opnieuw, de oude versie op de bril wordt vervangen.

**Lukt de verbinding niet?** De laptop en de Quest moeten elkaar kunnen bereiken. Sommige netwerken
(zoals eduroam) blokkeren dat. Zet dan de laptop en de Quest op de hotspot van een gsm. Als alternatief
kan je de tour exporteren en openen via de [VR-viewer starter](https://github.com/ind-ing-bouwkunde-vr/vr-viewer).

**In VR:**

- Op je **linkerhand** zit een scherm, zoals een tablet. Richt met je rechtercontroller (je ziet een wit bolletje en de knop licht op) en druk op de trigger, of tik met de punt van je rechtercontroller op het scherm.
- Je kiest er **Start de rondleiding**, of je kijkt zelf rond door op icoontjes te richten.
- Tijdens de rondleiding staat er de volledige uitleg van de stap. Is de tekst lang, blader dan met **▼ verder**.
  Daaronder vind je **◀ Vorige · ▶ Beluister / ❚❚ Pauze · Volgende ▶** en **■ Stop de rondleiding**.
- **✕ VR verlaten** staat altijd rechtsboven op het scherm. Met knop **B of Y** verberg of toon je het scherm. Sneltoetsen tijdens de rondleiding: **A** = volgende stap, **X** = beluisteren/pauze.
- In een BIM-model: **rechter stick naar voren** = mikken met een boog, loslaten = **teleporteren** (met een korte zwarte overgang). Rechter stick links/rechts = draaien in stappen van 30°. Met de linker stick kan je ook lopen; dan verschijnt **tunnelzicht** tegen misselijkheid (uit te zetten op het handscherm).

## Samen-les (de docent leidt)

1. Open de tour op de laptop, klik op **Naar Quest** en vink **Samen-les** aan.
2. De studenten scannen de QR-code (of typen de code). Wie de tour al had, krijgt hem niet opnieuw. Klik op **Start de les**.
3. Linksboven verschijnt het **Samen-les-paneel**. Alle brillen volgen jou: ze gaan mee naar jouw standpunt, jouw positie in het BIM-model (met een zwarte overgang, nooit glijdend) en jouw stap van de rondleiding, en zien de icoontjes die jij opent. Studenten kijken zelf vrij rond; jij geeft de uitleg.
4. **👉 Aanwijzen**: klik daarna in het beeld; bij iedereen verschijnt op die plek een gele, pulserende ring.
5. Studenten kunnen op hun handscherm **Zelf rondlopen** kiezen. Met **Iedereen bij mij** haal je ze terug.
6. Het paneel toont per bril of ze volgen en hoeveel vragen ze juist hadden. Studenten kunnen op de Quest-pagina hun naam invullen.

**Gesproken uitleg op de Quest:** de Quest kan zelf geen tekst voorlezen. Laat de uitleg daarom op de laptop
inspreken: open *Bewerken › Rondleiding* en klik op **🔊 Maak audio**. Een Vlaamse computerstem
([Piper](https://github.com/rhasspy/piper), draait volledig in je browser) spreekt elke stap in. De audio zit daarna
in de tour en gaat mee naar de Quest. De eerste keer wordt de stem gedownload (± 65 MB), daarna gaat het snel.
Je kan ook per stap zelf iets inspreken met **● Opnemen**.

## Veiligheid en gezondheid

VR kan **bewegingsziekte (motion sickness)** veroorzaken: duizeligheid, misselijkheid, zweten, hoofdpijn of
desoriëntatie, vooral bij bewegen in een BIM-model of bij 360°-video. Werftour toont daarom een
veiligheidswaarschuwing telkens je VR start.

- Gebruik VR zittend of in een vrije ruimte zonder obstakels, trappen of mensen binnen armlengte; stel de grens (Guardian) van je bril in.
- Begin met korte sessies en las regelmatig een pauze in (bv. elke 20 à 30 minuten).
- Stop meteen en zet de bril af als je je onwel voelt.
- Niet gebruiken bij gevoeligheid voor epilepsie of evenwichtsstoornissen zonder advies van een arts. Niet geschikt voor kinderen jonger dan 13 jaar.
- Ter beperking van bewegingsziekte draai je in een BIM-model in stappen van 30° (snap turn).
- Volg de gezondheids- en veiligheidsvoorschriften van de fabrikant van je VR-bril.

## Tips voor bestanden

- **360°-foto's:** exporteer in Insta360 Studio als 360°-foto (JPG, 2:1). Grote foto's worden automatisch verkleind tot 6144 px breed.
- **360°-video:** exporteer als mp4 met **H.264** (niet H.265), bij voorkeur 3840 × 1920. Splits lange bezoeken in delen.
- **IFC:** exporteer in Revit via *Bestand › Exporteren › IFC* (IFC 2x3 Coordination View of IFC4 Reference View).

## Bronnen en licenties

- 3D-weergave: [three.js](https://threejs.org) (MIT), [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) (MIT)
- IFC-lezer: [web-ifc](https://github.com/ThatOpen/engine_web-ifc) (MPL-2.0)
- Zip: [JSZip](https://stuk.github.io/jszip/) (MIT)
- Voorleesstem: [Piper](https://github.com/rhasspy/piper) via [vits-web](https://github.com/diffusionstudio/vits-web) (MIT), [ONNX Runtime Web](https://onnxruntime.ai) (MIT), stemmen nl_BE (Hugging Face), mp3 met [lamejs](https://github.com/zhuker/lamejs) (LGPL)
- Versturen naar de Quest: [PeerJS](https://peerjs.com) (MIT, WebRTC; de gratis PeerJS-server legt alleen de verbinding, de tour zelf gaat rechtstreeks), [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT)
- Demobeelden: [Poly Haven](https://polyhaven.com) (CC0), via de three.js-voorbeelden
- Demomodel: IFC-testbestand uit de web-ifc-repository (That Open Company)

---

Ontwikkeld in het kader van de masterproef *VR als leerhulpmiddel in bouwkundig onderwijs* (UGent, industriële wetenschappen bouwkunde).
