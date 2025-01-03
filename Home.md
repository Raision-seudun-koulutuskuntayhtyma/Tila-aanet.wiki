![Otsikko](https://github.com/user-attachments/assets/fe9b49d2-9a09-4423-8996-dcc4a5b5b201)

# Tilaäänet
Tässä yhteydessä **tilaäänellä (Spatial Audio)** tarkoitetaan äänimaailmaa, jossa kuulija voi hahmottaa äänen sijainnin suhteessa itseensä. Immersive Audio -termiä (suom. mukaansatempaava ääni) käytetään myös usein tilaäänen synonyyminä.  Nykyinen viihde- ja peliteollisuus käyttää tilaäänen tuottamiseen useita erilaisia tekniikoita. Perinteisin tapa tuottaa tilaääntä on ollut käyttää kahta stereo-kaiutinta, kuten useimmissa radioissa, televisioissa ja erilaisissa musiikin toistolaitteissa on tehty. Stereoääntä käytettäessä kuulija pystyy hahmottamaan tuleeko ääni vasemmalta tai oikealta ja jossain määrin myös arvioimaan, mikä on äänien suhteellinen etäisyys toisiinsa ja kuinka laajalta alueelta ääni tulee. Se ei kuitenkaan pysty antamaan kuulijalle tietoa tuleeko ääni ylä- tai alapuolelta tai kenties takaa.

![StereoJa712](https://github.com/user-attachments/assets/3fa285ce-a22b-453a-aa25-a89e47cbf443)

_Äänilähteen sijoittaminen tilaan stereo- ja surround 7.1.2 -miksauksessa_

Nykyaikaiset elokuvateatterit ja kodin viihdekeskukset käyttävä tyypillisesti kuutta (Surround 5.1) tai kahdeksaa (Surround 7.1) kaiutinta paremman kolmiulotteisen äänimaailman tuottamiseen. Sijoittamalla osa kaiuttimista kuuntelijan taakse saadaan aikaiseksi stereoääntä parempi syvyysvaikutelma. Uusimmissa elokuvateattereissa, museoiden dioraamoissa ja elämyspuistoissa kaiuttimien määrää on edelleen lisätty käyttämällä kattoon tai lattian alle sijoitettuja kaiuttimia tuottamaan kuulijalle tieto äänen korkeusasemasta. Esimerkiksi Surround 7.1.2 -järjestelmässä  on kaksi kattokaiutinta. Ne antavat jo melko tarkan äänen sijainnin, mutta vain tiettyyn kohtaan kuuntelutilaa (sweet spot), jota kuvaa edellisen kuvan punainen puolipallo. Jos halutaan laajalla kuuntelualueella toimiva tilaääni kaiuttimien määrää on kasvatettava entisestään. Kaiuttimien määrän lisääminen ja varautuminen tulevaisuuden toistotekniikoihin on johtanut siihen, että nykyisin ei enää välttämättä tuoteta erillistä stereo, Dolby 5.1 tai Dolby 7.1 -miksausta eri kaiutinyhdistelmille, vaan on kehitetty tallennusmuotoja, jotka mahdollistavat saman miksauksen käyttämisen millä tahansa toistolaitteistolla. Valitettavasti yhtä standardoitua järjestelmää ei ole, vaan miksaaja joutuu valitsemaan haluamansa tallennus- ja siirtomuodon muutamista eri vaihtoehdoista.

Kannettavien laitteiden ja puhelimien myötä kuulokkeiden käyttäjät ovat muodostuneet ehkä tärkeimmäksi kohderyhmäksi. Sama kolmiulotteinen äänimaailma on saatava myös heidän käyttöönsä. Stereoäänen kuuntelu kuulokkeista ei luo kolmiulotteista vaikutelmaa, koska korvaan välittyy ainoastaan toisen kanavan ääni. Kaiuttimia käytettäessä korvaan välittyy molempien kaiutinten ääni ja heijastukset kuuntelutilan eri pinnoista. Kuulokkeita käytettäessä äänet tuntuvat tulevan vasen-oikea-akselilla kuuntelijan pään sisältä.  Myöskään miksaajalla ei yleensä ole käytössään kaikkein hienoimpia ja kehittyneimpiä kaiutinjärjestelmiä, jolloin myös miksaaminen tilaääneksi tehdään usein pelkästään kuulokkeiden avulla. **Binaural**-termi kuvaa ihmisen kahden korvan hahmottamaa tilaääntä. Siihen vaikuttavat kallon koko ja korvien muoto. Niistä on tehty keskivertomalleja, jotka mahdollistavat tilaäänen miksaamisen kuulokkeita käyttävälle suurelle yleisölle. Markkinoilla on useita sekä maksullisia että ilmaisia työkaluja binaural-äänen tuottamiseen. 

![Binaural](https://github.com/user-attachments/assets/90fabfe4-bfa2-416d-85d7-04bde4bbe3d8)

_Kuulokkeilla tapahtuvan tilaäänen miksaukseen tarkoitetuilla ohjelmilla sijoitetaan äänilähde oikeaan kohtaan  tilassa (Anaglyph-liitännäinen) ja mahdollistetaan äänen muuttuminen pään liikkeiden mukaan (Waves NX -liitännäinen)._

Miksaaja joutuu käyttämään tilaäänen tuottamiseen ohjelmistoa, joka **koodaa (encode)** äänityksen haluttuun siirtomuotoon. Sen jälkeen koodattu äänitiedosto toimitetaan käyttäjälle, joka **purkaa koodauksen (decode)** kaiutinjärjestelmän tai kuulokkeiden vaatimaan muotoon.

Tässä Wikissä tutustutaan ilmaisiin työkaluihin joiden avulla voidaan tuottaa ja tallentaa kolmiulotteista tilaääntä. **Digitaalinen äänityöasema (Digital Audio Workstation, DAW)** toimii näiden työkalujen alustana. Monikanavaisen äänen käsittelyyn soveltuvat DAW-ohjelmistot eivät ole ilmaisia, mutta alle sadalla eurolla voi hankkia sopivan työkalun. Esimerkeissä on käytetty **Reaper**-ohjelmaa [https://www.reaper.fm/](https://www.reaper.fm/). 

## Tilaäänen koodaaminen
Kolmiulotteinen ääni voidaan miksata suoraan halutulle kaiutinkokoonpanolle tai useita erilaisia kokoonpanoja tukevaan siirtoformaattiin. Tässä yhteydessä käsitellään seuraavia tallennus- ja siirtomuotoja:

| Standardi | Käyttötarkoitus |
|---|---|
Ambisonics | 3D-videoissa, virtuaalitodellisuuden (Virtual Reality, VR) ja lisätyn todellisuuden (Augmented Reality, AR) sovelluksissa käytettävät muodot
Dolby Atmos | Teattereiden ja muiden julkisten tilojen tilaäänten miksaus ja jakelu
ITU (International Telecommunication Union)| Kansainväliset standardit tilaäänen kanavien järjestyksestä esim. 5.1 tai laajempiin kaiutinkokoonpanoihin
Mpeg-H | Standardi sisältää videomääritysten lisäksi 3D-äänen lisäämisen useammassa eri formaatissa

# Terminologiaa
Äänituotannossa on hyvä tuntea keskeiset termit sekä englanniksi että suomeksi. Niiden avulla ohjekirjojen lukeminen ja ohjelmistojen käyttäminen on suhteellisen helppoa. Seuraavassa kuvassa on tyypillinen digitaalisen audiotyöaseman käyttöliittymä:

![image](https://github.com/user-attachments/assets/6e42d063-11a0-476b-81f0-40f3d5dec531)

_Reaper DAW:n käyttöliittymä_

| Numero | Suomi | Englanti |
|---|---|---|
1 | Raita | Track
2 | Otto | Take
3 | Kanava ja sen ääni | Channel audio
4 | Väylä tai kansio | Bus / Folder
5 | Mikseri | Mixer
6 | Master-raita | Master (track)

## Miksaus
Miksauksen tarkoituksena on yhdistää eri äänilähteet yhdeksi kokonaisuudeksi siten, että halutut äänet kuuluvat tasapainoisesti ja selkeästi toisiaan peittämättä. Perinteisesti työ on suoritettu erillisellä analogisella mikserilaitteistolla säätämällä äänilähteiden äänenvoimakkuutta ja sijaintia stereoavaruudessa. Yhdistetty ääni tallennettiin miksauksen yhteydessä stereoraidaksi ns. master-nauhalle. Analogisia miksereitä käytetään edelleenkin live-tuotannoissa, joita ei ole tarkoitus nauhoittaa. Digitaaliset moniraitatallentimet ja tietokonepohjaiset audiotyöasemat ovat pitkälle syrjäyttäneet analogiset mikserit studiotuotannoissa. Suurissa studioissa äänitasojen ja panoroinnin eli stereosijainnin säätäminen tapahtuu miksauskonsoleiden avulla. Pienemmissä studioissa saatetaan käyttää pelkästään tietokonoetta tai tietokoneen ja ns. DAW-ohjaimen (DAW-controller) yhdistelmää. 

![image](https://github.com/user-attachments/assets/b9e70d8c-b697-403c-b47b-1dce394889c2)

_Behriger X-touch audiotyöasemaohjaimen liuilla (slider / fader) säädetään raitojen äänen voimakkuutta ja nuppien (knob / rotary) avulla panorointia._

Työn helpottamiseksi käytetään erilaisia äänen prosessointiin tarkoitettuja laitteita ja ohjelmistoja. Taajuuskorjaimen eli ekvalisaattorin (Equaliser) avulla voidaan vahvistaa tai vaimentaa haluttuja taajuuksia. Huonetila saattaa resonoida ei-toivotusti tai esiintyjän äänessä saattaa olla korostuneita taajuuksia, joita halutaan vaimentaa. Suhisevia S-kirjamia, paukkuvia P- ja B-kirjaimia voidaan pehmentää ja äänen parhaita ominaisuuksia voidaan korostaa.

![image](https://github.com/user-attachments/assets/79940265-f817-442b-a805-6aba84f58586)

_TDR Nova on ilmainen dynaaminen ekvalisaattori, jolla on korostettu äänen alakeskialueen ääntä ja leikattu liian kuuluvia S-äänteitä. Ylipäästösuodattimella kaikkein matalimpia ääniä on leikattu voimakkaasti hälyäänten vähentämiseksi._

Dynamiikkatyökaluilla (Dynamic Processor) taas vaikutetaan äänen voimakkuuden vaihteluihin, vaimennetaan ei-toivottuja taustaääniä, estetään äänen säröytyminen tai tehdään säröä tarkoituksellisesti esim. Sähkökitaran ääneeen. Kaikujen ja viipeiden avulla parannetaan kuuntelijan tilakokemusta.

![image](https://github.com/user-attachments/assets/c136d02d-9a10-4399-8a27-5a0c6f513fc4)

_TDR Kotelnikov on kompresori, jolla voidaan pienentää sekä nopeita äänihuippuja että keskimääräistä (RMS) äänen voimakkuutta. Se on tarkoitettu pääasiassa masterointiin, mutta sitä voi käyttää myös yksittäisen raidan tai väylän kompressorina._

## Masterointi
Miksauksen jälkeen tallenne valmistellaan julkaisua varten. Masteroinnissa pyritään löytämään sopiva tasapaino erilaisten kuunteluympäristöjen suhteen: kuuntelutilana voi olla HiFistin olohuone, auton audiojärjestelmä, kuntoilijan korvanapit tai kesämökin vanha monoradio. Lisäksi masteroinnissa huomioidaan erilaiset jakeluformaatit, kuten äänilevy, CD tai DVD ja erilaiset suoratoistopalvelut.  

# Ohjelmistoja
Tilaäänen miksaamiseen, koodaamiseen ja dekoodaamiseen käytettäviä ohjelmia on paljon, osa ohjelmista on ilmaisia, mutta parhaimmat ohjelmistot ovat hyvinkin kalliita. Ilmaisillakin ohjelmistoilla pystytään tekemään useimmat äänitykset ja koodaukset. Osassa DAW-ohjelmistoja on sisäänrakennetut työkalut esim. Dolby Atmos -projektien läpivientiin. Sen sijaan esim. Reaper-sovellukseen työkaluja joudutaan lisäämään **VST-laajennuksina** (Virtual Studio Tools). **Davinci Resolve Studio** -videoeditori sisältää valmiina Dolby Atmos -tuotantoon tarvittavat työkalut. Ilmaisversiosta ne sen sijaan puuttuvat. Davinci Resolven vanhempia versioita (< 19.0) ei myöskään kannata käyttää Ambisonics-tuotantoihin, vaan ne kannattaa tehdä DAW-ohjelmistolla. Reaper ja useimmat muut ammattikäyttöön suunnitellut DAW-ohjelmistot soveltuvat parhaiten tilaäänituotantoon, vaikka osa videoeditointiohjelmistoista tarjoaakin työkalut tilaääniraitojen tuottamiseen. Seuraavassa taulukossa on eräitä keskeisiä ja yleisesti käytettyjä ilmaissovelluksia:

| Sovellus tai liitännäinen | Käyttötarkoitus | Latauslinkki |
|---|---|---|
VR Micro DearReality | Binaural-miksausaukset, yksinkertainen käyttöliittymä | https://www.dear-reality.com/pages/download-dearvr-micro
Anaglyph | Binaural-miksausaukset, laajat säätömahdollisuudet | http://anaglyph.dalembert.upmc.fr/
IEM Plugin Suite | Ambisonics-tuotantaoihin tarvittavia liitännäisiä | https://plugins.iem.at/
SPARTA | Tilaäänen reaaliaikaiseen tuottamiseen ja analysointiin tarkoitettujen työkalujen repositorio | https://github.com/leomccormack/SPARTA/tree/v1.7.1
Zoom Ambionics Player | Zoom VR -mikrofoninen Ambionics tallennusmuotojen konversio-ohjelma, jossa on myös miksauksessa tarvittavia työkaluja| (https://zoomcorp.com/en/us/software-product-page/software-sub-cat/zoomambisonicsplayer/)
Dolby Atmos Composer Essential | Dolby Atmos -miksaus | https://fiedler-audio.com/dolby-atmos-composer-essential/
MPEG-H Authoring Suite | Työkalut MPEG-H-tuotantoon | https://mpegh.com/mas/