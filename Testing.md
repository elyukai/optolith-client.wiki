*Side note:* There's currently no international version of this document available!

# Gezielte Tests

Jeder Bereich in Optolith hat andere Schwerpunkte, was getestet werden sollte, und worauf man besonders achten sollte. Darauf werde ich hier eingehen.

Unter &raquo;Bonus&laquo; liste ich die Sachen auf, die nicht zwangläufig erforderlich sind, aber, wenn jemand die Zeit, ich mich riesig darüber freuen würde, wenn das auch in den Test einbezogen wird.

Generell gilt: **Regeltechnisch identische** Einträge brauchen nicht doppelt geprüft werden. In jedem Abschnitt definiere ich nochmal, was genau das in diesem Fall bedeutet. Auch, wenn es nicht genannt wird: Wikitexte sind **nie** regeltechnisch identisch, wer die überprüft, muss es bei jedem Eintrag einzeln machen!

Vorweg aber das Wichtigste: Vielen Dank für eure Zeit!

## Feedback geben/Bugs melden

Bitte alles in #allgemein-dev auf dem Discord-Server! 😃

## Spezies

*Regeltechnisch identisch:* –

- Stimmt der Wikitext in Optolith mit dem aus den Büchern überein?
    - Bonus: Stimmt die Formatierung überein? (**fett**, *kursiv*, Absätze, Listen etc.)
- Stimmen die in *Profil > Übersicht* angezeigten Formeln mit denen im Buch überein?

## Kulturen

*Regeltechnisch identisch:* –

- Stimmt der Wikitext in Optolith mit dem aus den Büchern überein?
    - Bonus: Stimmt die Formatierung überein? (**fett**, *kursiv*, Absätze, Listen etc.)

## Professionen

*Regeltechnisch identisch:* Auswahlmöglichkeiten identisch, Voraussetungen identisch

- Stimmt der Wikitext in Optolith mit dem aus den Büchern überein?
    - Bei den Voraussetungen sollten korrekte AP-Angaben stehen.
    - Bonus: Stimmt die Formatierung überein? (**fett**, *kursiv*, Absätze, Listen etc.)
- Funktionieren alle Auswahlmöglichkeiten für die Profession (im sich nach der Auswahl öffnenden Fenster)
    - Werden die Kosten korrekt berechnet? (falls vorhanden)
    - Sind die zur Auswahl gestellten Optionen die richtigen? (z. B. bei auszuwählenden Kampftechniken: Sind es auch die richtigen?)
    - Wird "Fertigstellen" richtig freigeschaltet, wenn alles erledigt; umgekehrt, wird es nicht freigeschaltet, wenn etwas fehlt?
    - Bonus: Werden die gewählten Optionen auch richtig in den Helden eingetragen hinterher?
        - Auch Voraussetzungen?
    - Bonus: Überschreiben die Elemente der Variante korrekt die der Basisprofession?
    - **Wichtig:** In der Regel braucht ihr jeden Block (also Spezialisierungsauswahl, Kampftechnikauswahl etc. wäre jeweils ein Block) nur einmal prüfen. Sollte sich jedoch innerhalb eines Blocks das Interface verändern (z. B. gibts bei "Eine Kampftechnik der folgenden auf 10: Armbrüste, Bögen, Schwerter" nur eine Liste, bei "Eine Kampftechnik der folgenden auf 10, eine weitere auf 8: Armbrüste, Bögen, Schwerter" allerdings zwei), müssen alle Varianten getestet werden.<br>**Varianten der Blöcke:**
        - Zaubertricks:
            - Ein Zaubertrick
            - Zwei Zaubertricks
        - Kampftechniken:
            - Eine Kampftechnik auf X
            - Zwei Kampftechniken auf X
            - Eine Kampftechnik auf X, eine weitere auf Y
        - Flüche für X AP: *keine* (gibt nur eine Version)
        - Sprachen und Schriften für X AP: *keine* (gibt nur eine Version)
        - Fertigkeitsspezialisierung:
            - Fertigkeitsspezialisierung für X
            - Fertigkeitsspezialisierung für X oder Y
        - Talente für X AP: *keine* (gibt nur eine Version)
        - Geländekunde: *keine* (gibt nur eine Version)
        - Fremdzauber für Tradition (Gildenmagier): *keine* (gibt nur eine Version)

## Vorteile/Nachteile/Sonderfertigkeiten

*Regeltechnisch identisch:* Voraussetzungen identisch, Kosten identisch, Auswirkungen identisch

- Werden die Voraussetzungen korrekt beachtet?
    - Auch bei einzelnen Auswahlmöglichkeiten und Stufen?
- Sind die AP-Kosten korrekt?
    - Insbesondere bei Stufen
    - Insbesondere bei Kosten, die auf einer anderen Auswahl basieren (z. B. Persönlichkeitschwächen)
- Können die Voraussetzungen danach auch nicht mehr verändert werden?
    - Werden Einträge als aktiv vorausgesetzt, dürfen sie nicht mehr entfernt werden können.
    - Werden Eintrage als inaktiv ("kein Nachteil X" etc.) vorausgesetzt, dürfen sie nicht mehr hinzugefügt werden können.
- Kann ein Eintrag erst hinzugefügt werden, wenn die dafür notwendigen Auswahlen getroffen wurden? (bei einer SF mit Stufen muss erst eine Stufe ausgewählt werden, bei z. B. einer Fertigkeitsspezialisierung müssen immer ein Talent und ein dazugehöriges Anwendungsgebiet gewählt werden)
- Viele Sonderfertigkeiten haben bestimmte Auswirkungen. Hohe Weihe gibt zum Beispiel zusätzliche Karmapunkte pro Stufe. Oder andere schalten neue Anwendungsgebiete für Talente frei. Werden diese Auswirkungen auch von Optolith richtig beachtet?
    - Besonderes Augenmerk gilt da komplexen Sonderfertigkeiten wie den magischen und karmalen Traditionen sowie Stilsonderfertigkeiten.
- Bonus: Stimmt der Wikitext in Optolith mit dem aus den Büchern überein?
    - Bonus: Stimmt die Formatierung überein? (**fett**, *kursiv*, Absätze, Listen etc.)

## Talente

*Regeltechnisch identisch:* Probeneigenschaften gleich

- Funktioniert die Beschränkung des FW durch Erfahrungsgrade und Maxima durch die Probeneigenschaften (und ggf. anderen hier nicht aufgelisteten Einschränkungen)?
- Stimmt der Wikitext in Optolith mit dem aus den Büchern überein?
    - Unter "Neue Anwendungsgebiete" sind natürlich nicht nur die aus dem Regelwerk gelistet, sondern aus allen Publikationen. Falls bekannt (also ihr müsst da jetzt nicht extra nach suchen), werden auch alle angezeigt?
    - Bonus: Stimmt die Formatierung überein? (**fett**, *kursiv*, Absätze, Listen etc.)

## Kampftechniken

*Regeltechnisch identisch:* Leiteigenschaften gleich

- Funktioniert die Beschränkung des KtW durch Erfahrungsgrade und Maxima durch die Leiteigenschaften (und ggf. anderen hier nicht aufgelisteten Einschränkungen)?
- Werden AT/PA/FK richtig berechnet? (siehe Heldenbogen)
- Stimmt der Wikitext in Optolith mit dem aus den Büchern überein?
    - Bonus: Stimmt die Formatierung überein? (**fett**, *kursiv*, Absätze, Listen etc.)

## Zaubersprüche/Rituale/Zaubertricks/Magische Handlungen

*Regeltechnisch identisch:* Traditionsliste identisch oder zumindest für die aktuelle Frage irrelevant, Probeneigenschaften gleich

- Werden Zauber entsprechend der aktuellen Tradition als Fremdzauber angezeigt?
- Funktioniert die Beschränkung des FW durch Erfahrungsgrade und Maxima durch die Probeneigenschaften (und ggf. anderen hier nicht aufgelisteten Einschränkungen)?
- Funktioniert die Beschränkung der Menge durch Erfahrungsgerade, auch und insbesondere für Fremdzauber?
- Werden die Zauber auf dem Heldenbogen richtig dargestellt?
    - Fremdzauber korrekt hervorgehoben?
    - Bonus: Kurzformen des Wikieintrags korrekt? (Kosten, Dauer, Reichweite, Zauberdauer)
- Stimmt der Wikitext in Optolith mit dem aus den Büchern überein?
    - Inklusive Zaubererweiterungen
    - Bonus: Stimmt die Formatierung überein? (**fett**, *kursiv*, Absätze, Listen etc.)

## Liturgien/Zeremonien/Segnungen

*Regeltechnisch identisch:* Traditionsliste identisch oder zumindest für die aktuelle Frage irrelevant, Probeneigenschaften gleich

- Werden fremde Liturgien entsprechend der aktuellen Tradition ausgeblendet?
- Funktioniert die Beschränkung des FW durch Erfahrungsgrade und Maxima durch die Probeneigenschaften (und ggf. anderen hier nicht aufgelisteten Einschränkungen)?
- Werden Segnungen bei Halbgöttern korrekt eingeschränkt?
- Funktioniert die Beschränkung der Menge durch Erfahrungsgerade?
- Stimmt der Wikitext in Optolith mit dem aus den Büchern überein?
    - Inklusive Liturgieerweiterungen
    - Bonus: Stimmt die Formatierung überein? (**fett**, *kursiv*, Absätze, Listen etc.)

## Ausrüstung

*Regeltechnisch identisch:* –

- Stimmt der Wikitext in Optolith mit dem aus den Büchern überein?
    - Inklusive Vorteile/Nachteile
    - Bonus: Stimmt die Formatierung überein? (**fett**, *kursiv*, Absätze, Listen etc.)

## Liste für Betatest 1

*Zauber* beinhaltet auch *Rituale* und *Magische Handlungen*, außer es ist etwas anderes genannt.
*Liturgien* beinhaltet auch *Zeremonien*, außer es ist etwas anderes genannt.

⏲ markiert Bereiche, die vermutlich etwas zeitaufwändiger sind als andere

*Zauber* beinhaltet auch *Rituale* und *Magische Handlungen*, außer es ist etwas anderes genannt.
*Liturgien* beinhaltet auch *Zeremonien*, außer es ist etwas anderes genannt.

⏲ markiert Bereiche, die vermutlich etwas zeitaufwändiger sind als andere

1. Alle Spezies; alle Kulturen; alle Professionen des Regelwerks **@tfk**
2. Professionen aus AMA1, AKO1, SKR, AGÖ und SWK **@Scorbuter**
3. ~~Vorteile des Regelwerks **@Glagroon**~~
4. ~~Vorteile aus AMA1, AKO1, SKR, AGÖ, ANA, K&T und SWK **@Tengwean**~~
5. ~~Nachteile des Regelwerks bis (einschließlich) Schlechte Eigenschaft **@Heisenberg6626**~~
6. ~~Nachteile des Regelwerks ab (einschließlich) Schlechte Regeneration (Astralenergie), aus AMA1, AKO1, SKR, AGÖ, ANA, ABE und SWK **@Heisenberg6626**~~
7. ~~Talente und alle Kampftechniken **@Tengwean**~~
8. ~~Zauber aus Regelwerk **@RGLMNN**~~
9. ~~Zauber aus SWK und AMA1 bis (einschließlich) Foramen **@Roach**~~
10. Zauber aus AMA1 ab (einschließlich) Fortifex bis (einschließlich) Xenographus **@Acidian**
11. ~~Melodien und Tänze von Zauberbarden und -tänzern aus AMA1 **@Taugenix**~~
12. ~~Zaubertricks & Segungen **@Pupu**~~
13. ~~Liturgien des Regelwerks **@Pupu**~~
14. Liturgien aus AGÖ bis (einschließlich) Innere Ruhe
15. ~~Liturgien aus AGÖ ab (einschließlich) Klarer Geist bis (einschließlich) Eisbärgestalt **@Tsafried**~~
16. ~~Liturgien aus AGÖ ab (einschließlich) Erinnern bis (einschließlich) Zwergwalgestalt **@Pupu**~~
17. Allgemeine Sonderfertigkeiten des Regelwerks (+ Sprachspezialisierungen) **@Tsafried**
18. ~~Kampfsonderfertigkeiten des Regelwerks **@Heisenberg6626**~~
19. Schicksalspunkt-SFs, Magische SFs, Stab-SFs, Karmale SFs und Bann-/Schutzkreis-SFs aus dem Regelwerk **@Tsafried**
20. Allgemeine SFs aus AKO bis (einschließlich) Leibdiener
21. Allgemeine SFs aus AKO ab (einschließlich) Liebling der Massen, Schicksalspunkt-SFs aus AKO
22. ⏲ (Allgemeine) Kampf-SFs und Kampfstil-SFs aus AKO
23. Erweiterte Kampf-SFs aus AKO
24. ~~(Allgemeine) Magische SFs aus AMA1 **@Jordok**~~
25. ⏲ Zauberstil-SFs und Erweiterte magische SFs aus AMA1
26. ~~Stabzauber und Bannschwertzauber aus AMA1, Dolchrituale aus SKR **@Oel**~~
27. ~~Zauberinstrumentenzauber und Zauberkleidungszauber aus AMA1 **@Oel**~~
28. ~~⏲ Zaubervarianten **@Heisenberg6626**~~
29. Kugelzauber und Steckenverzauberungen aus AMA1, Alter Adersin-Stil aus ARÜ1, SFs aus ABE1, SFs aus ANA, SFs aus K&T, SF Deichbauer + Ahnenzeichen aus SKR
30. ~~Zeremonial-SFs S. 14–32 aus AGÖ **@Taugenix**~~
31. ~~Zeremonial-SFs S. 35–53 aus AGÖ **@Taugenix**~~
32. Zeremonial-SFs ab S. 56, Predigten, Visionen und Allgemeine karmale SFs bis (einschließlich) Improvisierte Liturgie (Gesten) aus AGÖ
33. Allgemeine karmale SFs ab (einschließlich) Karmale Regeneration, Liturgiestil-SFs bis (einschließlich) Wildhüter aus AGÖ
34. Liturgiestil-SFs ab (einschließlich) Bilderstürmer, Erweiterte karmale SFs bis (einschließlich) Gebieter aus AGÖ
35. Erweiterte karmale SFs ab (einschließlich) Geistkontrolle
36. ⏲ Magische Traditionen
37. ⏲ Karmale Traditionen **@Morgoth**
38. ~~Ausrüstung aus AGÖ und SWK **@Glagroon**~~
39. ~~Ausrüstung ab (einschließlich) Herbarium Kuslikum aus ARÜ1, sowie alle Ausrüstung aus SKR **@Glagroon**~~
40. ~~Ausrüstung aus AKO, bis (einschließlich) Gwen Petryl, fingerkuppengroß aus ARÜ1 **@Glagroon**~~
41. ~~Nahkampfwaffen des Regelwerks **@Glagroon**~~
42. ~~Fernkampfwaffen des Regelwerks + alle weiteren Ausrüstungsgegenstände bis (einschließlich) Pelzmütze des Regelwerks **@Glagroon**~~
43. ~~Ausrüstung des Regelwerks: von (einschließlich) Rock bis (einschließlich) Halskette, Gold **@Glagroon**~~
44. ~~Ausrüstung des Regelwerks: von (einschließlich) Ohrring, Bronze bis (einschließlich) Kutsche **@Glagroon**~~
