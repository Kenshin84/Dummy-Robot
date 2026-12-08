# Politges i corretges de la versió personal

La transmissió escollida és **GT2 (2GT), pas 2 mm**. El recompte del muntatge v164 és de quatre politges de 16 dents i dues de 20 dents. És una referència de treball per al redisseny. El nombre final depèn de quins eixos mantinguin la corretja i quins passin a acoblament directe.

| Muntatge de referència | Quantitat | Perfil | Forat | Zona dentada |
| --- | ---: | --- | --- | --- |
| J2/J3 | 2 × 20T | GT2, pas 2 mm | Segons l’eix real de cada costat | La revisió a SolidWorks va indicar 4 mm en una politja; comprovar aquesta parella. |
| J4 | 2 × 16T | GT2, pas 2 mm | Segons l’eix real de cada costat | Confirmar amb els motors i suports nous. |
| J5 | 2 × 16T | GT2, pas 2 mm | Segons l’eix real de cada costat | Confirmar amb els motors i suports nous. |

## Forats i gruixos abans de comprar

La mesura anterior de l’usuari és de **Ø5 mm de forat** i **4 mm de zona dentada**. Comprova-la a cada politja. L’entrada de 5 mm del reductor anunciat és la interfície que rep l’eix motor. Si la politja es munta a la sortida del planetari, el seu forat ha de coincidir amb el diàmetre de sortida real, encara pendent de registrar.

Cal mesurar el gruix axial total amb brides i cub, l’espai lliure dins de la carcassa, la llargada disponible de l’eix i l’accés al cargol presoner. La corretja ha de tenir joc lateral entre les brides. Els 4 mm de zona dentada no determinen per si sols l’amplada útil de la corretja.

Si es manté una parella de 16T/16T o 20T/20T, la corretja transmet 1:1 i conserva la reducció efectiva de 100:1. Una parella conductora 16T i conduïda 20T abans del reductor dona 125:1; la parella inversa dona 80:1. Són càlculs per a una etapa abans del reductor. Si la corretja és a la sortida, cal reconstruir el recorregut de la transmissió per comprovar la relació final.

Per calcular la llargada aproximada d’una corretja oberta, amb distància entre centres `C` en mm i dents `z1`, `z2`, es pot fer servir `L ≈ 2C + (z1 + z2) + (z2 − z1)² / (π² C)` per a GT2 de pas 2 mm. Tria una llargada comercial de nombre enter de dents (`L / 2`) i comprova que el tensor permet muntar-la. La comprovació de contacte i recorregut al CAD tanca la selecció.

Abans de canviar el braç, registra si cada politja va a l’eix del motor, a una entrada independent o a la sortida d’un planetari. Aquest punt decideix el forat, la relació efectiva i la necessitat d’un rodament per suportar la tensió de corretja.
