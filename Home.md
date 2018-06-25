Welcome to the pillarsofeternity-2-german-patch wiki!

Pillars 2 hat dazu gelernt, was Textauszeichnungen angeht.

    <i>Kursiv</i>
    <b>Fett</b>
    <g>Link auf Stichpunkte der Enzyklopedie, zu verwenden, wenn das Wort in gebeugter Form auftaucht, aber der Link funktionieren soll</g>
    <xg>Verhindert, dass auf Stichpunkte der Enzyklopedie ein Link gesetzt wird. Z. B. Damit beim Wort Stark im Satz "Ich bin stark." nicht auf die Inspiration Stark verwiesen wird.</xg>


    Wand aus vielen Farben – <#FF0000>Rot!</color>
    Wand aus vielen Farben – <#FB8000>Orange!</color>
    Wand aus vielen Farben – <#FFFF00>Geld!</color>
    Wand aus vielen Farben – <#00FF00>Grün!</color>
    Wand aus vielen Farben – <#26b4fc>Blau!</color>
    Wand aus vielen Farben – <#0000FF>Indigo!</color>
    Wand aus vielen Farben – <#9c439f>Violett!</color>
oder benannte Farben

    <color="red">Rot</color>

Items

    <link="gamedata://b863a8c3-ed3b-4787-8b3f-2bdea96c47a1">Machtschwung</link>

Enzyklopädie

    <link="glossary://GlossaryEntry_Action_LieAhull">treiben unter Top und Takel</link>

Icons

    <sprite="Inline" name="action_fire" tint=1>

Tooltips

    <link="stringtooltip://cyclopedia/49">Lauerers</link>

Sprachen

    <link="neutralvalue://Vailian: Gebt mir den Seelenverschlinger!">„Derme o Engoliero me Espirs!“</link>

Kursiv + Weißer Text in Texten die normalerweise Grau sind. Z.B. das Log von scripted Interactions. In scripted Interactions selbst nur Kursiv. Für die Visionen des Wächters.

    <ispeech>Ich wünsche mir etwas Besseres für ihn als dich.</ispeech>

Schachteln ist erlaubt

    <link="glossary://GlossaryEntry_Action_FireCannons"><sprite="Inline" name="action_fire" tint=1></link>

# Hinweise zur Übersetzung

## Übersetzung häufig vorkommender Eigennamen / Wort-Neuschöpfungen

* Burn (damage) => Brand(schaden)
* Corrode (damage) => Zersetzungs(schaden)
* Crush (damage) => Wucht(schaden)
* Freeze (damage) => Frost(schaden)
* Pierce (damage) => Stich(schaden)
* Raw (damage) => Direkt(schaden)
* Shock (damage) => Schock(schaden)
* Slash (damage) => Hieb(schaden)

## Inspirationen:
* Quick - Schnell
* Nimble - Flink
* Swift - Schwungvoll
* Insightful - Einsichtig
* Aware - Aufmerksam
* Strong - Stark
* Tenacious - Hartnäckig
* Intuitive - Intuitiv
* Energized - Munter
* Fit - Fit
* Hardy - Zäh
* Robust - Robust
* Steadfast - Standhaft
* Resolute - Resolut
* Courageous - Mutig
* Smart - Klug
* Acute - Scharfsinnig
* Brilliant - Brillant

## Diverses
* animancer => Beseeler
* kith => Gestandene
* watcher => Wächter
* will-o-wisp => [Irrlicht](http://de.wikipedia.org/wiki/Irrlicht)
* niedergeschlagen => niedergestreckt

## Herkunftsbezeichnungen
* (Eir) Glanfath
 * Glanfathaner
 * glanfathanisch
* Dyrwald
 * Dyrwälder
 * dyrwälderisch
* Aedyr
 * Aedyrer
 * aedyrisch
* Eothas
 * Eothasier
 * eothasisch
* Readceras
 * Readceraner
 * readceranisch

## Inspirationen und Wirkungen
Für die automatische Einfärbung für https://www.nexusmods.com/pillarsofeternity2/mods/32 ist es nötig, dass nicht alzuviele verschiedene Wörter verwendet werden um das Gleiche auszudrücken. Folgendes ist der Block an RegEx der für die Deutschsprachigen Texte zur Anwendung kommt. Für die Meisten formen wurde generelle Großschreibung erzwungen, was orthographisch zwar falsch ist aber für die Sache der Einheitlichkeit vernachlässigt wird. Blenden und Erblinden hat eine interessant Eigenschaft im Deutschen, es ist zwar das gleiche Ergebnis, dass man nichts sieht, aber das eine kommt von zu viel, das andere von zu wenig Licht. Da die Zauber in PoE mit beidem arbeiten brauchen wir beide Formen.

	// DE_patch
	// Verfassung
	"(Fit(te)?)", "(Zäh(e)?)", "(Robust(e)?)",
	"([Ee]rkrank)(te|t|en)", "(\\b|Ge)(schwächt(e)?)", "(Entkräftet)(e|\\b)",
	// Entschlossenheit
	"(Standhaft(e)?)", "(Resolut(e)?)", "(Mutig(e)?)",
	"(Geschockt)(e|\\b)", "(Verängstig)(te|t|en)", "([Ee]rschütter)(ter|t|n)",
	// Gewandheit
	"(Schnelle?n?)", "(Flink(e)?)", "(Schwungvoll(e)?)",
	"(Humpeln)(\\b|d\\b|de)", "(Bewegungsunfähig)(e|\\b)", "(G?e?lähmt)(e|\\b)",
	// Intellekt
	"(Klug(e)?)", "(Scharfsinnig(e)?)", "(Brillant(e)?)",
	"(Verwirrt)(e|\\b)", "(Bezaubert)(er|e|\\b)", "(Beherrscht)(e|\\b)",
	// Macht
	"(Stark(e)?)", "(Hartnäckig(e)?)", "(Munter(e)?)",
	"(Taumeln)(de|d|\\b)", "([^(]Benommen)(e|heit|\\b)", "(Betäub)(en|te|t)",
	// Wahrnehmung
	"(Einsichtig(e)?)", "(Aufmerksam(e)?)", "(Intuitiv(e)?)",
	"(Abgelenkt)(er|e|\\b)", "(Desorientiert)(e|\\b)", "(G?e?blende|[Ee]rblinde)(te|t|n[^d])",