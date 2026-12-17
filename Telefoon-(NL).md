Bouw je een mobiele app, dan zie je hem in het paneel **Telefoon** live op een virtuele Android-telefoon of op je eigen Android-telefoon, naast je werk. Je kunt erop tikken, vegen en typen, net als op een echte telefoon.

Dit werkt voor apps met **Expo**, **React Native**, **Flutter**, **Tauri v2** en voor gewone **Android-projecten** (Kotlin of Java). iOS volgt later.

## Eenmalig: Android installeren

1. Open een project en klik rechts op **Telefoon**.
2. Lees de licentievoorwaarden van de Android SDK van Google (via **Lees ze**) en vink aan dat je akkoord gaat.
3. Klik op **Android installeren**.

Coodoo installeert dan de officiële Android-tools van Google, de emulator, een telefoonbeeld en een virtuele telefoon. Dat is eenmalig een paar GB en kan even duren. Heeft Coodoo nog geen Java 17 of nieuwer, dan installeert het Java 21 erbij.

Heb je Android Studio al, dan gebruikt Coodoo die tools en maakt het alleen de virtuele telefoon erbij.

## De telefoon gebruiken

- **Telefoon starten** zet de virtuele telefoon aan. De eerste keer duurt dat even.
- **Klik** op het scherm om te tikken, **sleep** om te vegen. Klik op het scherm en **typ** om tekst in te voeren; Enter en Backspace werken ook.
- Onder het scherm staan **Terug**, **Home**, **Recente apps** en **Draaien**.
- **Uitzetten** zet de telefoon uit. Sluit je Coodoo, dan gaat hij ook uit.

## Je eigen telefoon koppelen

Wil je je app op een echte telefoon testen? Klik bovenin het paneel op **Telefoon koppelen**. Eenmalig zet je op je telefoon de ontwikkelaarsopties aan: ga naar **Instellingen › Over de telefoon** en tik 7 keer op **Buildnummer**.

- **Met kabel**: zet in **Ontwikkelaarsopties** de optie **USB-foutopsporing** aan en sluit de telefoon aan met een USB-kabel. Tik op je telefoon op **Toestaan**.
- **QR-code** (Android 11 of nieuwer): zet in **Ontwikkelaarsopties** de optie **Draadloze foutopsporing** aan, tik op **Apparaat koppelen met QR-code** en scan de code in Coodoo. Je telefoon en computer moeten op hetzelfde wifi-netwerk zitten.
- **Met code** (Android 11 of nieuwer): tik bij **Draadloze foutopsporing** op **Apparaat koppelen met koppelingscode** en neem het IP-adres met poort en de code van zes cijfers over in Coodoo.

Gekoppelde telefoons staan bovenin het paneel naast **Virtuele telefoon**. Klik er een aan: je ziet het scherm in Coodoo en kunt erop tikken, vegen en typen. **Bouwen en starten** zet je app op de telefoon die je gekozen hebt. Een telefoon via wifi koppel je los met **Ontkoppelen**; een telefoon aan de kabel haal je los door de kabel eruit te halen.

De namen van de menu's kunnen per merk iets verschillen.

## Coodoo kijkt mee op de telefoon

De agents kunnen je app op de telefoon zelf bekijken en bedienen: een screenshot nemen, de knoppen en teksten op het scherm lezen, tikken, scrollen, typen en de foutmeldingen en crashes van je app lezen. Zo kan de chat naar een scherm kijken als je vraagt "wat is er mis met het inlogscherm?", en kan het team controleren wat het in je app heeft veranderd.

- Je app moet op de telefoon staan: klik eerst op **Bouwen en starten**.
- Standaard gebruiken de agents alleen de **virtuele telefoon**.
- Je **eigen telefoon** alleen als je hem kiest en **Coodoo mag deze telefoon bedienen** aanzet. Dat geldt tot je hem loskoppelt of Coodoo sluit.
- Ook dan blijven ze **in je app**. Staat een andere app vooraan, zoals het startscherm, WhatsApp of Instellingen, dan tikt Coodoo niet en opent je app weer. Home en Recente apps kunnen ze niet gebruiken.
- Ze typen alleen verzonnen testgegevens, nooit een sleutel uit de kluis.
- **Na elke taak loopt het team zelf door je app**, net als bij een web-app. Coodoo zet de nieuwste versie op de telefoon, of laadt hem opnieuw als hij al draait. Daarna opent het de app, scrolt door het eerste scherm en tikt de tabbladen onderin langs, met een screenshot van elk scherm. Een crash, een leeg scherm of fouten in het logboek gaan naar de ontwikkelaar en de reviewer. Is er geen telefoon die de agents mogen gebruiken, dan start Coodoo de virtuele telefoon. Staat **App starten en bekijken** uit in de instellingen van de autopilot, dan slaat Coodoo dit over.
- Terwijl een agent de telefoon bedient, zie je bovenin het paneel wat hij doet. Met **Stoppen** mag geen enkele agent de telefoon nog bedienen, tot je op **Weer toestaan** klikt.

**Als iets niet lukt**

Lukt de controle op de telefoon niet, dan slaat Coodoo hem over met een korte reden in het logboek. Het werk gaat altijd door.

- **Geen telefoon beschikbaar:** de virtuele telefoon startte niet binnen 5 minuten, of je eigen telefoon is losgekoppeld of de schakelaar staat uit. Start de virtuele telefoon in dit paneel, of zet **Coodoo mag deze telefoon bedienen** weer aan.
- **Je hebt Coodoo op de telefoon gestopt:** na **Stoppen** tikt en scrolt Coodoo meteen niet meer. Klik op **Weer toestaan** om de controle de volgende keer weer te laten lopen.
- **Er staat een andere versie van de app op de telefoon:** klik op **Oude versie verwijderen en opnieuw bouwen** (zie hieronder).
- **Bouwen duurde langer dan 20 minuten:** Coodoo wacht niet langer. Kijk bij **Uitvoer** waar het bouwen bleef hangen.
- **De telefoon gaf geen antwoord:** elke stap op de telefoon mag een minuut duren, de hele controle 40 minuten. Daarna stopt Coodoo. Vaak helpt het om de virtuele telefoon opnieuw te starten.
- **Coodoo was niet bereikbaar:** is Coodoo gesloten terwijl een agent de telefoon gebruikt, of geeft Coodoo geen antwoord, dan krijgt de agent één korte zin, zoals "Coodoo is not reachable. Is Coodoo still open?". Daar staat geen adres of sleutel in. De agent kan het later opnieuw proberen.
- **Crashes van andere apps** op je eigen telefoon komen nooit in het verslag. Sleutels en wachtwoorden in de foutmeldingen van je app maakt Coodoo onleesbaar.

## Je app bouwen en starten

Onder de telefoon staat welk soort app Coodoo in je project ziet en op welke telefoon hij komt. Klik op **Bouwen en starten**:

- **Expo**: Coodoo start je app in Expo Go op de telefoon. Heeft je project een dev build (`expo-dev-client`), dan bouwt Coodoo die.
- **React Native**: met `react-native run-android`.
- **Flutter**: met `flutter run`. Met **Herladen** zie je wijzigingen meteen. Flutter moet op je computer staan.
- **Tauri v2**: met `tauri android dev`. Coodoo installeert Rust en de Android NDK erbij als die ontbreken.
- **Android-project**: Coodoo bouwt en installeert de app met Gradle en opent hem.

**Lukt het installeren van Rust niet?** Dan staat in **Uitvoer** in één zin wat er misging. Coodoo laat geen halve Rust achter en verandert niets aan je computer. Bij **geen verbinding** of **duurde te lang**: controleer je internet of VPN en start de app opnieuw. Bij **een fout van de server** of **een afwijkend controlegetal**: probeer het later opnieuw. Konden **de Rust-onderdelen voor Android** niet worden toegevoegd, dan geldt hetzelfde; de details staan erboven in **Uitvoer**. Heb je Rust al zelf geïnstalleerd (met rustup), dan gebruikt Coodoo die.

Bij Expo, React Native en Tauri zie je wijzigingen van de agents vanzelf terug. Met **Uitvoer** zie je wat er tijdens het bouwen gebeurt. Lukt het niet, dan staat daar waarom. Met **Vraag het Coodoo** stuur je de melding naar de chat, zodat Coodoo helpt het op te lossen.

Staat de app al op je telefoon met een andere handtekening, bijvoorbeeld uit de Play Store, dan kan Android hem niet vervangen. Coodoo zegt dat en biedt **Oude versie verwijderen en opnieuw bouwen**. De gegevens van die app op je telefoon gaan dan verloren.
