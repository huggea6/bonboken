# Bönboken

[Öppna webbappen](https://bonboken-ortodox.honedtulip8.chatgpt.site) · Kräver ägarens inloggning.

En svensk bönbok i östortodox tradition med 128 texter och 39 tillfällen. Välj kort, mellan eller lång bön. Tiderna är uppskattningar. Bönerna omfattar traditionella texter, fria återgivningar och nyskrivna böner för enskilt bruk.

## På telefonen

* **iPhone via Safari** — Öppna länken, tryck på Dela, välj Lägg till på hemskärmen och aktivera Öppna som webbapp. Öppna sedan ikonen med internetanslutning första gången.
* **Android** — Bonboken.apk är ett signerat Android-paket för Android 8 eller senare.
* **iPhone via IPA** — Bonboken.ipa är en osignerad arm64-version för iOS 15 eller senare. Den behöver signeras och förses med en giltig Apple-profil. Den går inte att direktinstallera via Safari. Den medföljande versionen har inte testats på en fysisk iPhone.

[Android](Bonboken.apk) · [iPhone för signering](Bonboken.ipa) · [Källkod](Bonboken-Source.zip)

## Bygg från källkod

* Öppna ios/Bonboken.xcodeproj i Xcode på Mac. Välj ett team under Signing & Capabilities och ett tillgängligt bundle-ID. Kör på en ansluten iPhone eller bygg ett arkiv för distribution med ditt Apple-konto.
* Öppna android/ med JDK 17, Android SDK 35 och Gradle 8.9. Kör gradle assembleDebug för en egen testversion. Använd en separat nyckel för egna versioner.
* Webbappen finns i web/. Servera katalogen över HTTPS. Lägg en kopia av Bonboken.ipa bredvid index.html för filhämtning under På iPhone.
* Installationsfilerna ligger separat från källkoden. Inga privata signeringsnycklar, Apple-profiler eller åtkomstuppgifter ingår.

Bokmärken och läsinställningar lagras lokalt per installation. Källhänvisningar finns under Aa i appen. Typsnittet Source Serif 4 använder SIL Open Font License, se OFL.txt.
