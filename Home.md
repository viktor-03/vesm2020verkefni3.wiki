3.1 Arduino og raspberry pi
1. Hver er munurinn á arduino uno og raspberry pi?
raspberry pi er mini computer og getur verið með mörg forrit í einu en arduino er microcontroler getur bara keyrt eitt í einu.
maður þarf sd kort fyrir raspberry pi en arduino er með plás á sér.
raspberry pi getur létilega tengt netinu en arduino þarf external hardware til að tengjast netinu.

2.Hvenær og afhverju getur það verið gagnlegt að tengja Arduino og Raspberry Pi saman?
það getur verið gott að tengja þá saman því þá færðu fleyri pinna og léttara að kóða í arduino.

3.2 Serial tenging með usb, Arduino til RPi
1.Láttu Arduino senda strenginn “Hello from Arduino” til Raspberry Pi. Raspberry Pi við móttöku prentar út strenginn og lætur LED blikka.
https://youtu.be/UhasPiFb2mk

3.3 Serial tenging, RPi til Arduino
ég náði öllum kóðanum rétt en það kom alltaf villa þegar að ég reyndi að kveikja á led ljósunum 

3.4 til 3.7
ég er með iphone get ekki gert þetta

3.8
1.Hvað er SPI? Hverjir eru helstu kostir og ókostir?

Kostir: Það hefur fullkominn sveigjanleika fyrir bitana sem eru fluttir þ.e.a.s. ekki takmarkaðir við 8 bita orð, Það hefur mjög einfalt tengi vélbúnaðar.

Ókostir: Það þarf meiri pinna á IC-pakka til að bera saman við I²C, Það styður aðeins eitt aðal tæki, Engar villuleiðbeiningar.

2.Hvenær er betra að nota SPI fremur en Serial Ports (TX og RX)?
SPI is better for a short distance.

3.Hver er helsti munurinn á SPI og I2C og hvenær myndir þú frekar nota SPI?

I2C er samskiptareglur um hálf tvíhliða.    SPI er full-duplex siðareglur.

I2C er betra fyrir langlínur.           SPI er betra í stuttri fjarlægð.


3.9 og 3.10
þú sagðir okkur að geyma þetta 