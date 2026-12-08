# Configuració actual

La reducció nominal de tots els reductors nous és **100:1**, confirmada per l’usuari el 8 de desembre de 2026. La relació efectiva de cada articulació també depèn de les politges i de qualsevol transmissió intermèdia.

| Grup | Decisió o component | Estat |
| --- | --- | --- |
| Reductors NEMA 17 | [Planetari AliExpress 1005003499502668](https://es.aliexpress.com/item/1005003499502668.html), variant 100:1 | Reducció confirmada. L’anunci indica entrada de 5 mm. Cal registrar la sortida, la llargada i el muntatge real per eix. |
| Braç J2/J3 | [R4 d’encaix](../../4.Model/Personal/J2-J3/R4/README.md) | Basada en R3, comprovada estàticament amb dos MG17-G100 i dos 42SHD0034-20B del muntatge. Prova física i resistència pendents. |
| Encoders NEMA 17 | L’usuari ja els té | Referència, diàmetre, gruix, connector i posició de l’imant pendents de registrar. |
| Motors J4–J6 | [AliExpress 1005010684595725](https://es.aliexpress.com/item/1005010684595725.html), reducció nominal 100:1 segons l’usuari | La fitxa no s’ha pogut llegir. Mida de motor, eix, corrent i llargada total pendents de comprovar. |
| Encoders dels motors petits | Per preparar | Disseny i encaix pendents. |
| Transmissió | GT2, pas 2 mm. Referències de treball de 16 i 20 dents | [Selecció segons el muntatge](Transmissio-GT2.md). |
| Electrònica | A mida | Etapes de potència i sensors pendents de documentar. |

## Firmware i cinemàtica

El [firmware actual](../../2.Firmware/Core-STM32F4-fw/Robot/instances/dummy_robot.cpp) configura les relacions originals **50, 30, 30, 24, 30 i 50** per a J1–J6. Cal actualitzar-les quan es tanqui el recorregut mecànic de cada articulació.

Per a motor → politja conductora → corretja → politja conduïda → reductor → articulació, la relació efectiva és `100 × dents conduïda / dents conductora`. Amb acoblament directe és 100. Si hi ha més etapes, cal incloure-les al càlcul. El firmware ha d’emprar la relació exacta del reductor si la documentació del fabricant difereix de la nominal.

També cal comprovar els passos per volta dels motors nous, el sentit dels eixos, els límits de gir i la rutina de zero. Si canvien les distàncies entre eixos amb el nou braç, s’han de tornar a mesurar els paràmetres cinemàtics. Les dimensions originals al constructor del solver són 0,109; 0,035; 0,146; 0,115; 0,052 i 0,072 m.
