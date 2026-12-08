# Braç J2–J3 · R4 d’encaix

Revisió de prototip del 8 de desembre de 2026, basada en el [braç R3 aportat per l’usuari](../R3/Brac_J2-J3_R3.step). S’ha utilitzat el muntatge local `braç_test1.SLDASM`, amb la peça `J2-J3-baula-metallica.SLDPRT`, dos reductors `MG17-G100` i dos motors `42SHD0034-20B_nema_17`, en les posicions que havia definit l’usuari.

| Fitxer | Ús |
| --- | --- |
| [SLDPRT](Brac_J2-J3_R4.SLDPRT) | Obrir a SolidWorks. Sòlid importat; no reconstrueix l’arbre paramètric original. |
| [STEP del braç](Brac_J2-J3_R4.step) | Substituir el braç al muntatge; conserva les coordenades del R3. |
| [STL](Brac_J2-J3_R4.stl) | Prova d’encaix impresa, unitats mm. Exportat amb SolidWorks. |
| [STEP de comprovació](Comprovacio-encaix-R4.step) | Braç R4 amb els motors i reductors en la posició del muntatge de referència. Geometria estàtica, sense relacions de posició. |
| [Resultat geomètric](Verificacio.txt) | Solapaments calculats amb cada sòlid dels components. |

## Canvis

S’han ampliat els allotjaments dels dos reductors amb buidats cilíndrics de diàmetre 42,6 mm, per a envolupants de 42 mm. S’han afegit alleujaments locals rectangulars per als elements que interferien, amb 0,3 mm de marge per costat respecte de les seves envolupants. A les formes irregulars, el marge resultant pot ser superior.

Es conserva la referència geomètrica del R3 i la posició dels components del muntatge. No s’han mogut motors ni reductors per amagar les interferències. Volum del braç: de 114.538,29 a 95.065,85 mm³, aproximadament un 17 % menys de material.

## Comprovacions i límits

- Un sòlid vàlid després dels buidats; caixa envolupant aproximada 59,85 × 51 × 194 mm.
- Solapament volumètric nul amb els altres 57 sòlids del muntatge, en aquesta posició (llindar de comprovació 0,01 mm³).
- STL binari: 11.528 triangles i totes les arestes compartides per dos triangles a tolerància de comparació de 0,0001 mm.
- Importació i exportació de SolidWorks sense errors ni avisos.

**És una revisió de prova d’encaix.** Falta validar gruixos residuals, rigidesa, càrregues, fixació i suport dels reductors, accés als cargols, recorregut complet, corretges, cablejat i encoders. El muntatge de comprovació no inclou geometria identificada d’encoders: el seu encaix continua pendent. Els buidats poden requerir reforços abans d’utilitzar el braç amb càrrega; el STL no acredita resistència estructural.

Per provar-lo, obre primer el STEP de comprovació. Al teu muntatge de treball, substitueix la peça del braç per l’R4 en una còpia i revisa les relacions de posició, perquè les referències de cares poden canviar. Imprimeix primer una prova d’encaix sense càrrega.

![Vista del braç R4](Vista-R4.png)
