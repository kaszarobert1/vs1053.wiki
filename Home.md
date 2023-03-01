<h2>SPI-os midiGM szintetizátort VS1053-al</h2>
<p>
Ez egy egyszerű General Midi kompatibilis szintetizátor VS 1053-al. Multiplexelt billentyűzet, lcd kijelző, sd kártya lejátszás stb...
</p>
<h2>A VS1053 regisztereinek beállításáról</h2>

<p>Ugye alapból a <a href="https://www.hestore.hu/search.php?q=vs1053">vs1053</a>-hoz lehet két függvénytárat letölteni pl. van egy 1053sdfat függvénytár Arduino-ra, illetve az Adafruit-os. Körülbelül mindkettő ugyanazt csinálja, hogy mp3-lejátszót csinál az eszközből, ami nekem nem nagyon jön be.
Ezen az oldalon egy SPI-os midiGM szintetizátort csinálnak belőle, ami nekem nagyon megtetszett. Illetve nem használ külső függvénytárat! Alapból a szabványos SPI-os kommunikációt használja, és a VSWriteRegister, és a VSLoadUserCode függvényei a hardverspecifikusak.
Ugye a VSWriteRegister-rel tudom írni az adatlapon bemutatott regisztereket. Nekem sikerült is a VOL(0xB) és aBASS(0x2) regisztereket elérnem. A VOL regiszterben a két oldal hangerejét lehet változtatni 0-FF-ig. A BASS regiszter elvileg a magas és mély hangszín kiemelésére szolgál. 4-4-4-4 biten megadva az értékeket. (frekvencia, level)Ezek teljesen jól működnek nekem eddig. A többi regiszternél viszont nem egyszerű az írás, mivel sokszor csak egy adott biten tárolnak információkat, és ahhoz, hogy azt megváltoztassam, előbb ki kell olvasnom az adott regiszter értékét, és azt vagyolni az én értékemmel. Ehhez pedig nem ált rendelkezésemre VSReadRegister függvény.</p>
<p>Most a write és az adatlap alapján ezt sikerült összehoznom.</p>
<p>Ez volt a write:</p>
<p>
  <i> void VSWriteRegister(unsigned char addressbyte, unsigned char highbyte, unsigned char lowbyte) {<Br/>
      while (!digitalRead(VS_DREQ)) ; //Wait for DREQ to go high indicating IC is available<Br/>
      digitalWrite(VS_XCS, LOW); //Select control<Br/>
      //SCI consists of instruction byte, address byte, and 16-bit data word.<Br/>
      SPI.transfer(VS_WRITE_COMMAND); //Write instruction<Br/>
      SPI.transfer(addressbyte);<Br/>
      SPI.transfer(highbyte);<Br/>
      SPI.transfer(lowbyte);<Br/>
      while (!digitalRead(VS_DREQ)) ; //Wait for DREQ to go high indicating command is complete<Br/>
      digitalWrite(VS_XCS, HIGH); //Deselect Controlv
    }<Br/>
</i>

</p>
<p>Ez lett a read:</p>

  <i> 
unsigned int VSReadregister(unsigned char reg)<br/>
    {<br/>
      unsigned char inHigh;<br/>
     unsigned char inLow;<br/>
      while (!digitalRead(VS_DREQ)) ; //Wait for DREQ to go high indicating IC is available<br/>
      digitalWrite(VS_XCS, LOW); //Select control<br/>
      //SCI consists of instruction byte, address byte, and 16-bit data word.<br/>
      SPI.transfer(VS_READ_COMMAND); //Read instruction<br/>
      SPI.transfer(reg);<br/>
      inHigh=SPI.transfer(0xff);<br/>
      inLow=SPI.transfer(0xff);<br/>
      while (!digitalRead(VS_DREQ)) ; //Wait for DREQ to go high indicating command is complete<br/>
      digitalWrite(VS_XCS, HIGH); //Deselect Control<br/>
      return (unsigned short)(inHigh<<8)+inLow;<br/>
   }
</i>


<p>Kis különbség van a típusokban. Ugye a write egy alsó és egy felső bájtot kap meg. A read viszont egy int típusú adattal tér vissza. Mivel 16bites regiszterekről van szó, ezért ez megfelelőnek tűnik így. </p>
<p>Ugye kiolvastam az SCIMODE regiszter értékét és ezt kaptam:
B0100100000000000
Az adatlap szerint, a 14-es és a 11-es bit van bekapcsolva, tehát native SPI módban van az eszköz, illetve a line csatlakozó az aktív.
Megpróbáltam bebillenteni a 15. bitet, mely a 24..26 MHz-es órajelnél kell beállítani, és lefeleződött a kimeneti mintavételi frekvenciám, egész űrhangja lett az eszköznek... </p>

<p>
Az adatlapon írtak szerint sikerült is beállítanom nagyobb frekvenciára. Az egy sáv polifóniája nem változott, az ugyanúgy 1-2-3 hang. Viszont, ha több csatorna szól egyszerre, nem csuklik meg a hangszer hangja. A SCICLOCKF regisztert az adatlap ajánlása szerint állítottam be.
A következő kódot küldtem el a regiszternek:
</p>
<p>
<i>
    VSWriteRegister(0x03, B01001000,B01000000);<br/>
    Serial.println("regiszterművelet");<br/>
    int data=VSReadregister(0x3);<br/>
    Serial.println(data);<br/>
</i>
</p>
<p>
<p>A kiolvasás visszaadta a beállított értéket. A változás egyébként nem annyira szembetűnő a működésen, de nem csuklik meg a MIDI dob egyidejű lejátszáskor, ha másik MIDI csatorna hangszerén játszom. </p>


<p>Az alap hangmagasság az órajel állítástól picit elcsúszott a MIDI hangszíneknél. Valószínűleg a SCFREQ-nál ezért lehet 10biten szabályozni a frekvenciát, hogy finomhangolható legyen a valódi mintavételezés időzítése.</p>
<p>
Ami viszont elengedhetetlennek látszik,hogy valóban ki tudjuk használni ezt a VS1053 DSP-ét, hogy az SCI wram-ot elérjük. Ugye van egy SCIWramaddress regiszterem. Ha ide beírok egy címet, akkor  tudom írni és olvasni, a hozzá tartozó adatot. Na itt elérhetővé válnának a speciális funkciók például a MIDI reverb, illetve akár kész program is feltölthető lehet. Természetesen a dsp a saját fejlesztő környezetével is programozható(VLSI Solution), de akkor rendelkezni kell a fejlesztőkészlettel, ami ugye nem ingyenes.
</p>