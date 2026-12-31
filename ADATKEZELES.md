# Jókor – Adatkezelési tájékoztató

**1.2 – 2026. december 31. (Apple-webes technikai kiegészítés; tervezet)**  
**Érintett verziók:** Jókor 2.1 (Android), webes 2.1-es tesztkiadás és a Jókor tesztelői visszajelző űrlap. Az Apple-webes kiegészítés tájékoztató jellegű; a 2.1.1–2.2 új funkcióinak teljes adatvédelmi felülvizsgálata még szükséges.

> Az adatkezelő nevét, e-mail-címét és a tesztelői visszajelzések megőrzési idejét a fejlesztő jóváhagyta. Közzététel előtt a szolgáltatói feltételeket, a naplózást és a még ellenőrzendő jogalapokat pontosítani kell.

## 1. Az adatkezelő

- Név: Oroszi Mihály
- Adatvédelmi kapcsolattartás: [ezustcsikos@gmail.com](mailto:ezustcsikos@gmail.com)
- Projekt: [Jókor – GitHub](https://github.com/ezustcsikos/jokor)
- Webes alkalmazás: [Jókor](https://jokor-ido.ezustcsikos.chatgpt.site)

A Jókor magyar nyelvű, mesterséges intelligenciával támogatott, jelenleg tesztelés alatt álló, önálló fejlesztés. Az alkalmazás célja, hogy a telefonból vagy böngészőből személyre szabható órát, időjárási információs felületet, rádiót és napi áttekintőt biztosítson.

## 2. Milyen adatokat használ a Jókor?

A Jókor használatához jelenleg nincs szükség külön Jókor-fiók létrehozására. A 2.1-es vizsgált forráskódban nincs saját központi felhasználói adatbázis, beépített reklámkövető vagy külön analitikai szolgáltatás. Ettől függetlenül a hálózati funkciók működéséhez külső szolgáltatásokhoz kapcsolódik, amelyek technikai adatokat, például IP-címet kaphatnak.

### Helymeghatározás és időjárás

A felhasználó GPS-alapú helymeghatározást vagy kézi településkeresést választhat. Helymeghatározás esetén az eszköz által szolgáltatott földrajzi koordináták, kézi kereséskor a keresett település neve szükséges. A kiválasztott hely koordinátáit a Jókor az időjárási és levegőminőségi adatok lekéréséhez továbbítja az Open-Meteo szolgáltatásnak. A településnév keresése ugyanezen szolgáltató geokódoló felületét használja. Androidon a hely nevének meghatározásához az Android geokódoló szolgáltatása is igénybe vehető.

A helyadatok megadásának elutasítása nem akadályozza a kézi településválasztást. A helyadatok felhasználási célja a kiválasztott helyhez tartozó időjárás megjelenítése, nem a felhasználó útvonalának követése. A választott hely és a korábban letöltött időjárási adatok helyben tárolhatók.

### Kamerás mozgásérzékelés (Android)

A választható kamerás kijelzőaktiválás célja annak érzékelése, hogy a készülék előtt mozgás történik. A funkció a kamera képkockáinak fényességváltozását a készüléken, átmenetileg elemzi. A vizsgált megvalósítás nem végez arcfelismerést, nem rögzít videót, nem menti a kameraképeket, és nem továbbítja azokat interneten. Mikrofonengedélyt nem kér. A funkció kikapcsolható, a kameraengedély visszavonható.

A készülék elhelyezésekor ügyelj arra, hogy a funkció mások magánszféráját ne zavarja.

### Naptár és reggeli tájékoztató (Android)

Engedélyezés esetén a Jókor az Android naptárszolgáltatásából olvashatja a naptárak azonosítóját, nevét, fióknevét és színét, valamint a kiválasztott naptárak eseményeinek címét, időpontját, egész napos jellegét, színét és az esemény állapotára vonatkozó, a megjelenítéshez szükséges adatokat. A cél a napi programok megjelenítése, az emlékeztetők és az opcionális hangos tájékoztató.

A Jókor nem kér naptárírási jogosultságot, nem módosítja a naptár eredeti bejegyzéseit, és a vizsgált kódban nincs olyan saját szerveres funkció, amelyre az események tartalmát feltöltené. Az Androidon korábban beállított Google vagy más naptárfiók meglévő szinkronizálását az adott szolgáltató kezeli.

Az opcionális magyar nyelvű felolvasás a készülék szövegfelolvasó motorját használja. A megvalósítás hálózati kapcsolatot nem igénylő magyar hangot választ; ha ilyen nem áll rendelkezésre, a felolvasás elmaradhat. A hangos tájékoztatót olyan környezetben használd, ahol az elhangzó programok mások előtt is megismerhetők.

### Naptár a webes változatban

A webes alkalmazásban kézzel rögzített és naptárfájlból (.ics) importált események a böngésző helyi tárhelyén maradnak. Az import egyszeri művelet; a jelenlegi változatban nincs közvetlen Google-fiókos bejelentkezés vagy automatikus Google Naptár-szinkronizálás. A Google Naptár gomb a szolgáltató külön felületét nyitja meg.

### iPhone és iPad – a webes változat

Az iPhone és iPad felhasználók a Jókor webes változatát használhatják Safariban, illetve a főképernyőre helyezett webappként. Ez nem natív iOS/iPadOS alkalmazás. Az Android-specifikus jogosultságok az Apple-eszközökre nem vonatkoznak. A webes helymeghatározás a böngésző és a rendszer engedélybeállításaitól függ; a település kézzel is megadható.

A webes naptár kézi bejegyzések és ICS-fájl importálásával működik; a Jókor nem olvassa közvetlenül az Apple rendszer-naptárát, és nincs élő iCloud- vagy Google Naptár-szinkron. A böngészős helyi tárolásra és külső szolgáltatásokra az előző bekezdések vonatkoznak. A főképernyős webapp és a Safari tárolója rendszertől függően eltérhet; a helyi adatok törlésének módja az adott rendszerverzió és böngésző beállításaitól függ.

A felolvasási funkció a platformon elérhető beszédhangtól függ. A webapp nem garantálja az ébresztést vagy rádiólejátszást zárolt kijelzőn vagy felfüggesztett böngésző mellett.


### Internetrádió

A rádió lejátszásához az alkalmazás közvetlenül a kiválasztott rádióadás internetes streamjéhez kapcsolódik. Az online rádióadó-kereső a Radio Browser nyilvános keresőrendszerének továbbítja a keresett adó nevét. A rádiószolgáltatók és a kereső technikai kapcsolatadatokat (például IP-címet, kérés időpontját) kezelhetnek.

A kedvencek, egyénileg megadott rádiónevek és streamcímek, a hangerő és az időzítők beállításai helyben tárolódnak. Ne adj meg URL-be ágyazott jelszót vagy más bizalmas hozzáférési adatot.

### Megjelenés, saját motívumok, beállítások

Az alkalmazás a megjelenési, ébresztési, hely- és rádióbeállításokat, valamint a választható egyéni képeket és egyéb helyi beállításokat az eszközön kezeli. Az Androidos alkalmazásbeállítások egy része a felhasználó döntésére JSON-fájlba exportálható és importálható. Az export helyét a felhasználó választja meg; felhős mappa választásakor annak szolgáltatója is kezelheti az exportált fájlt. Az alkalmazás automatikus Android-alkalmazásmentése a vizsgált manifestben tiltott.

A böngészős változat helyi tárhelyet (localStorage) használ többek között a beállítások, naptári programok és időjárási gyorsítótár megőrzésére. A jelenlegi webes kódban nincs külön analitikai sütikezelés. A webes tárhelyszolgáltató ettől függetlenül kezelhet technikai naplókat; más webhelyek megnyitásakor az adott szolgáltató sütiszabályai érvényesek.

## 3. Android-jogosultságok

| Jogosultság | Funkció |
| --- | --- |
| Internet, hálózati állapot | Időjárás, településkeresés, rádió és online adatok. |
| Hozzávetőleges és pontos hely | Választható helymeghatározás. |
| Kamera | Választható kamerás mozgásérzékelés. |
| Naptár olvasása | Kiválasztott naptárak napi áttekintése és emlékeztetői. |
| Értesítések | Ébresztő, rádiós szolgáltatás, naptári és egyéb alkalmazásértesítések. |
| Pontos ébresztés, rendszeróra elérése, teljes képernyős ébresztés | Az ébresztő időzítése és kezelése, rendszerórához kapcsolódó funkciók. |
| Ébren tartás, előtérszolgáltatás és média-lejátszás | Óra- és rádiófunkciók működtetése, ideértve a háttérben szóló rádiót. |
| Újraindítás érzékelése | Ütemezett funkciók helyreállítása a készülék újraindítása után. |

Az engedélyek elérhetősége az Android verziójától és a készüléktől függ. A választható engedélyek az Android beállításaiban visszavonhatók; ekkor az érintett funkciók korlátozottan vagy egyáltalán nem működnek. A rendszerengedély a technikai hozzáférés engedélyezése; önmagában nem helyettesíti a megfelelő adatvédelmi jogalapot.

## 4. Külső szolgáltatások és címzettek

| Szolgáltatás | Miért kapcsolódik hozzá a Jókor? |
| --- | --- |
| [Open-Meteo](https://open-meteo.com/) | Időjárás, településkeresés, levegőminőség (CAMS-adatok). |
| [Radio Browser](https://www.radio-browser.info/) | Rádióadó-kereső. |
| Kiválasztott rádióadó és streamszolgáltató (pl. icast.connectmedia.hu) | Élő rádióadás lejátszása. |
| [HungaroMet / met.hu](https://www.met.hu/) | Külső időjárási radar és információk megnyitása. |
| Android rendszer és beállított naptár-/helyszolgáltató | Engedélyezett helymeghatározás, naptárhozzáférés, rendszerfunkciók. |
| OpenAI / ChatGPT Sites | A webes változat kiszolgálása. [Adatvédelmi tájékoztató](https://openai.com/policies/privacy-policy/). |
| GitHub | Az APK, a dokumentáció és a nyilvános hibabejelentések elérhetővé tétele. [Adatvédelmi tájékoztató](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). |
| Google Forms / Sheets | Önkéntes tesztelői visszajelzések fogadása és tárolása. [Adatvédelmi tájékoztató](https://policies.google.com/privacy?hl=hu). |

A külső webhelyek, platformok és rádiószolgáltatók adatkezelésére saját feltételeik is vonatkoznak. Egyes szolgáltatások használatakor az adatok az Európai Gazdasági Térségen kívülre is kerülhetnek. A fejlesztő részéről igénybe vett adatfeldolgozók szerepét, a vonatkozó adattovábbítási garanciákat és a tárhely naplózási/megőrzési feltételeit a közzététel előtt pontosítani szükséges: [szolgáltatónként ellenőrzendő és kiegészítendő, különösen Google Forms és tárhely].

## 5. Tesztelői visszajelzések

A [tesztelői űrlap](https://docs.google.com/forms/d/e/1FAIpQLSc47BIp1wRm0tlVtBtt-U_USP0-pnSoPBum99Wb95cPpezP3w/viewform) kitöltése önkéntes. A kérdőív a készülék és az alkalmazás használatával kapcsolatos információkat, értékeléseket, hibajelzéseket és fejlesztési ötleteket kér. E-mail-cím automatikus gyűjtésére nincs beállítva; a válaszadó opcionálisan megadhatja e-mail-címét a visszajelzéssel kapcsolatos kapcsolatfelvételhez. Az azonosító nélküli válasz is tartalmazhat személyes adatot, például szabad szövegben.

A visszajelzések célja a hibák feltárása, a megbízhatóság és a használhatóság javítása. Az egyedi űrlapválaszok nem nyilvánosak; a fejlesztésért felelős, hozzáférésre jogosult személyek férhetnek hozzájuk. A szolgáltató technikai adatkezelése ettől különálló. A GitHub Issues felületén tett bejelentések viszont nyilvánosan láthatók lehetnek.

Kérjük, a visszajelzésben ne adj meg bizalmas információt, jelszót, pontos lakcímet, más személy naptáradatait vagy egészségügyi adatot. Hibát bemutató képernyőképről takard ki az ilyen információkat.

## 6. Célok, jogalapok és megőrzés

A tesztelői visszajelzések megőrzési ideje az adatkezelő döntése alapján legfeljebb hat hónap. A táblázatban feltüntetett jogalapokat a tényleges adatkezelési körülmények alapján véglegesíteni szükséges.

| Cél | Javasolt jogalap (GDPR) | Megőrzés |
| --- | --- | --- |
| Felhasználó által kért online funkciók biztosítása | 6. cikk (1) b), amennyiben a szolgáltatás nyújtásához objektíven szükséges és fennáll a megfelelő szolgáltatási jogviszony. | Az eszközön mentett adatok törlésig vagy felülírásig; külső szolgáltatásoknál saját feltételeik szerint. |
| Választható hely-, kamera- és naptárfunkciók | 6. cikk (1) a), megfelelő tájékoztatáson alapuló, visszavonható hozzájárulás esetén; a végleges jogalap ellenőrzendő. | A helyi beállítások törlésig; a kameraképkockák csak az átmeneti feldolgozás idején. |
| Önkéntes tesztelői válaszok és opcionális kapcsolattartás | 6. cikk (1) a), önkéntes, megfelelő tájékoztatáson alapuló hozzájárulás. | Legfeljebb 6 hónapig a beküldéstől; a cél megszűnésekor korábban is törlendő. |
| Hibák kivizsgálása, alapvető szolgáltatásbiztonság, ha a fejlesztő ténylegesen kezel ilyen naplókat | 6. cikk (1) f), a működésbiztonsághoz fűződő jogos érdek, dokumentált érdekmérlegelés esetén. | [A tényleges naplókezelés és megőrzés alapján kitöltendő.] |

A megadott személyes adatok szükségessége funkciónként eltér: a választható funkciókhoz kért engedély vagy elérhetőség hiánya az adott funkciót korlátozza, az alapóra használatát nem. Az űrlap kitöltése és az e-mail megadása nem feltétele a Jókor használatának.

Az azonosításra alkalmatlanná tett összesített tesztelési eredmények hosszabb ideig megőrizhetők, amennyiben az érintettek többé nem azonosíthatók. Ha az adatkezelés jogalapja hozzájárulás, az bármikor visszavonható a korábbi kezelés jogszerűségének sérelme nélkül.

## 7. Adatbiztonság és törlés

Az Android változat az alkalmazás saját tárhelyét és az Android jogosultságkezelését használja, a vizsgált manifest pedig tiltja a titkosítatlan HTTP-forgalmat. A webes változat HTTPS-címen érhető el. A helyi tárolás önmagában nem jelenti azt, hogy minden tárolt adat külön titkosított. A készülékhez, böngészőprofilhoz vagy exportált fájlokhoz hozzáférő személyek adott esetben láthatják a tárolt adatokat.

A beállítások és a helyi adatok törlése Androidon: Beállítások → Alkalmazások → Jókor → Tárhely → Adatok törlése, illetve eltávolítás. Ez a Jókor saját adatait érinti, az eredeti rendszer-naptárbejegyzéseket nem. A webes változat adatai a böngészőben a Jókor webhelyhez tartozó tárolt adatok törlésével távolíthatók el. A külön exportált fájlokat a felhasználó a tárolási helyükön törölheti.

Az űrlapban beküldött azonosítható válasz törlését a megadott adatvédelmi e-mail-címen lehet kérni. Ha a válaszadó nem azonosítható, az adatkezelő kérhet a válasz beazonosításához szükséges információt, de nem gyűjt indokolatlanul további azonosító adatokat. Az adatkezelő gondoskodik az űrlap és a kapcsolódó táblázat hozzáférésének korlátozásáról, valamint a törlési kérelmek és a megőrzési határidők mindkét helyen történő végrehajtásáról. A személyes adatot tartalmazó tesztelői válaszokat és a kapcsolódó elérhetőségeket legkésőbb a beküldéstől számított hat hónap elteltével törli.

## 8. Érintetti jogok

Az alkalmazandó feltételek szerint kérhető hozzáférés a személyes adatokhoz, azok helyesbítése, törlése, az adatkezelés korlátozása, valamint adathordozhatóság. Jogos érdeken alapuló adatkezeléssel szemben tiltakozás nyújtható be. A hozzájárulás visszavonható. A kérelmeket a fenti adatvédelmi kapcsolattartási címen lehet benyújtani. Az adatkezelő a GDPR szerinti határidőn belül, főszabály szerint egy hónapon belül válaszol.

A vizsgált alkalmazáskódban nincs olyan személyes adatokon alapuló automatizált döntéshozatal vagy profilalkotás, amely joghatást vagy hasonlóan jelentős hatást gyakorolna a felhasználóra.

Panasz nyújtható be a Nemzeti Adatvédelmi és Információszabadság Hatósághoz (NAIH): [www.naih.hu](https://www.naih.hu/). Az érintettek bírósági jogorvoslatot is igénybe vehetnek.

## 9. Változások

Ez a tájékoztató a feltüntetett tesztverziókra vonatkozik. Új funkciók – különösen közvetlen Google-fiókos integráció, felhőszinkronizáció, központi hibajelentés vagy analitika – bevezetése előtt az adatkezelési tájékoztatót felül kell vizsgálni.

Jogszabályi háttér: [az Európai Parlament és a Tanács (EU) 2016/679 rendelete (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=hu), különösen az 5–6., 12–13., 15–22., 32. és 77. cikk.

---

Jókor – Őrizd a ritmust.
