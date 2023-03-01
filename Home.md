<h1>SPI-os midiGM szintetizátort VS1053-al</h1>

<p>Ugye alapból a <a href="https://www.hestore.hu/search.php?q=vs1053">vs1053</a>-hoz lehet két függvénytárat letölteni pl. van egy 1053sdfat függvénytár Arduino-ra, illetve az Adafruit-os. Körülbelül mindkettő ugyanazt csinálja, hogy mp3-lejátszót csinál az eszközből, ami nekem nem nagyon jön be.
Ezen az oldalon egy SPI-os midiGM szintetizátort csinálnak belőle, ami nekem nagyon megtetszett. Illetve nem használ külső függvénytárat! Alapból a szabványos SPI-os kommunikációt használja, és a VSWriteRegister, és a VSLoadUserCode függvényei a hardverspecifikusak.
Ugye a VSWriteRegister-rel tudom írni az adatlapon bemutatott regisztereket. Nekem sikerült is a VOL(0xB) és aBASS(0x2) regisztereket elérnem. A VOL regiszterben a két oldal hangerejét lehet változtatni 0-FF-ig. A BASS regiszter elvileg a magas és mély hangszín kiemelésére szolgál. 4-4-4-4 biten megadva az értékeket. (frekvencia, level)Ezek teljesen jól működnek nekem eddig. A többi regiszternél viszont nem egyszerű az írás, mivel sokszor csak egy adott biten tárolnak információkat, és ahhoz, hogy azt megváltoztassam, előbb ki kell olvasnom az adott regiszter értékét, és azt vagyolni az én értékemmel. Ehhez pedig nem ált rendelkezésemre VSReadRegister függvény.</p>
<p>Most a write és az adatlap alapján ezt sikerült összehoznom, most tesztelem:</p>
<p>Ez volt a write:</p>
<p>
    void VSWriteRegister(unsigned char addressbyte, unsigned char highbyte, unsigned char lowbyte) {
      while (!digitalRead(VS_DREQ)) ; //Wait for DREQ to go high indicating IC is available
      digitalWrite(VS_XCS, LOW); //Select control
      //SCI consists of instruction byte, address byte, and 16-bit data word.
      SPI.transfer(VS_WRITE_COMMAND); //Write instruction
      SPI.transfer(addressbyte);
      SPI.transfer(highbyte);
      SPI.transfer(lowbyte);
      while (!digitalRead(VS_DREQ)) ; //Wait for DREQ to go high indicating command is complete
      digitalWrite(VS_XCS, HIGH); //Deselect Control
    }

</p>
<p>
    unsigned int VSReadregister(unsigned char reg)
    {
      unsigned char inHigh;
      unsigned char inLow;
       while (!digitalRead(VS_DREQ)) ; //Wait for DREQ to go high indicating IC is available
      digitalWrite(VS_XCS, LOW); //Select control
      //SCI consists of instruction byte, address byte, and 16-bit data word.
      SPI.transfer(VS_READ_COMMAND); //Read instruction
      SPI.transfer(reg);
      inHigh=SPI.transfer(0xff);
      inLow=SPI.transfer(0xff);
      while (!digitalRead(VS_DREQ)) ; //Wait for DREQ to go high indicating command is complete
      digitalWrite(VS_XCS, HIGH); //Deselect Control
      return (unsigned short)(inHigh<<8)+inLow;
    }


</p>
<p>Kis különbség van a típusokban. Ugye a write egy alsó és egy felső bájtot kap meg. A read viszont egy int típusú adattal tér vissza. Mivel 16bites regiszterekről van szó, ezért ez megfelelőnek tűnik így. </p>
<p>Ugye kiolvastam az SCIMODE regiszter értékét és ezt kaptam:
B0100100000000000
Ugye az adatlap szerint, a 14-es és a 11-es bit van bekapcsolva, tehát native SPI módban van az eszköz, illetve a line csatlakozó az aktív.
Megpróbáltam bebillenteni a 15. bitet, mely a 24..26 MHz-es órajelnél kell beállítani, és lefeleződött a kimeneti mintavételi frekvenciám, egész űrhangja lett az eszköznek... </p>

<p>
Az adatlapon írta szerint sikerült is beállítanom nagyobb frekvenciára. Az egy sáv polifóniája nem változott, az ugyanúgy 1-2-3 hang. Viszont, ha több csatorna szól egyszerre, nem csuklik meg a hangszer hangja. A SCICLOCKF regisztert az adatlap ajánlása szerint állítottam be, amit már fentebb bemásoltam:[hivatkozás](https://www.hobbielektronika.hu/forum/topic_post_2430716.html#2430716)
A következő kódot küldtem el a regiszternek.
</p>