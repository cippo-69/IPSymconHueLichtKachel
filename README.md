# Hue Licht Kachel

Bedienkachel für die Symcon-Kachel-Visualisierung (HTML-SDK) zu einer Leuchte oder Gruppe aus dem Modul
„Philips HUE“ (Schnittcher, Modul `HUEDevice`).

## Zwei Ansichten, eine Instanz

- **Regler-Knopf** (Kachel unter 260 px Höhe): rundes Regler-Symbol mit Ring in der aktuellen Lampenfarbe.
  Tippen öffnet per `openObject` das **Einstellungsfenster** (Eigenschaft „Einstellungsfenster“: eine Kategorie mit
  einem Link auf diese Instanz). Ohne Kategorie öffnet es das Visu-Fenster der Hue-Instanz.
- **Einstellungsfenster** (Kachel ab 260 px Höhe): alle Einstellungen der Lampe
  - Ein/Aus, Erreichbarkeit; Regler-Symbol oben rechts schließt das Fenster (zurück zur Seite, in der die Einstellungskategorie liegt)
  - Helligkeit (Regler mit Verlauf in der Lampenfarbe)
  - Weiß: Farbtemperatur in Kelvin (Bereich aus dem Profil der Kelvin-Variable) und Vorgaben Kerze … Tageslicht
  - Farbe: Farbton, Sättigung und zwölf Farbvorgaben; die Helligkeit bleibt dabei erhalten
  - Effekte: Farbschleife (colorloop), einmal blinken, 15 s blinken, Blinken stoppen
  - **Szenen der Hue-Bridge** (ab 0.2): alle Raum-/Zonen-Szenen (GroupScene) mit dieser Lampe; die aktive Szene ist markiert
    (Lampe entspricht dem gespeicherten Zustand). Tippen ruft sie ab (nur diese Lampe oder ganze Szene, Eigenschaft
    „Szene abrufen“). „In … speichern“ schreibt den aktuellen Zustand dieser Lampe in die Szene (mit Rückfrage; übrige Lampen
    bleiben). „Neue Szene“ legt eine Szene im Raum der Lampe an, mit dem aktuellen Zustand aller Lampen des Raums; sie erscheint in der Hue-App.

Fehlt einer Lampe eine Fähigkeit (z. B. reine Weiß-Lampe ohne Farbe), blendet die Kachel den Teil aus.

## Einrichtung

1. Modulverwaltung → `https://github.com/cippo-69/IPSymconHueLichtKachel` hinzufügen.
2. Instanz „Hue Licht Kachel“ anlegen, Hue-Instanz auswählen.
3. Versteckte Kategorie für das Fenster anlegen (z. B. „W50 Büro Stripe RGB Einstellungen“), darin einen Link auf die Instanz;
   die Kategorie als „Einstellungsfenster“ eintragen.
4. In der Visu: Link auf die Instanz neben den Lampen-Button legen (Größe 1×1), im Fenster die Kachel groß stellen.
   Die Kachelgröße stellt man im Bearbeiten-Modus der Visu je Gerät ein.

### Szenen: Verbindung zur Bridge

Das Hue-Modul gibt seinen Bridge-Zugang nicht heraus und kann Szenen weder im Detail lesen noch speichern. Die Kachel legt deshalb
einen eigenen Zugang an (CLIP v1): Link-Taste auf der Bridge drücken, dann innerhalb von 30 s in der Instanz „Mit Bridge verbinden“.
Der Zugang liegt nur im Attribut der Instanz. Ab 0.4 übernehmen weitere Kacheln an derselben Bridge ihn automatisch von einer gekoppelten Kachel (Link-Taste nur einmal). Szenen werden alle 15 min und nach jedem Speichern neu gelesen.

## Eigenschaften

| Eigenschaft | Bedeutung |
|---|---|
| Hue-Leuchte oder -Gruppe | Instanz des Moduls `HUEDevice` |
| Einstellungsfenster | Kategorie, die der Regler-Knopf öffnet (optional) |
| Ein/Aus über andere Variable | optional, z. B. ein Fade-Schalter mit eigenem Aktionsskript |
| Überschrift in der Kachel (ab 0.8) | Text oben in der Kachel, leer = keine; gedacht für Kacheln, bei denen Titel und Vergrößern in den visuellen Einstellungen von Symcon ausgeblendet sind |
| Szene abrufen | nur diese Lampe (Zustand der Lampe aus der Szene) oder ganze Szene (alle Lampen des Raums) |

Geschaltet wird über die Aktionen der Hue-Variablen (`RequestAction`). Die Farbe geht über `PHUE_ColorSetOpt` mit der aktuellen
Helligkeit, weil `RequestAction` auf `HUE_Color` die Helligkeit aus dem RGB-Wert ableitet. Effekte über `PHUE_EffectSet`
und `PHUE_AlertSet`. Farben, Layout und Hell/Dunkel-Erkennung kommen aus dem Modul „Visu Design“ ab Version 1.6 (`W5D_GetCSS`, `W5D_GetTileCSS`, `W5D_GetTileJS`); im module.html steht nur CSS für Sonderelemente (Kopf mit Lampe, Farbfelder, Regler-Knopf der kleinen Kachel) mit Farben aus Visu Design.

## Stromkreise (ab 0.5)

Manche Hue-Lampen hängen hinter einem Schaltaktor (KNX, Z-Wave …) und sind ohne Strom an der Bridge nicht erreichbar.
In der Liste „Stromkreise“ trägt man je Aktor die Schaltvariable und die davon versorgten Hue-Lampen-IDs ein (leer = alle Lampen des Geräts).

- **Aus** in der Kachel: Lampen ohne Stromkreis bekommen einen Hue-Aus-Befehl, danach werden die Stromkreise ausgeschaltet.
  Lampen mit Stromkreis bekommen kein Hue-Aus, damit sie beim nächsten Einschalten am Taster wieder leuchten.
- **Ein** und jede Einstellung (Helligkeit, Farbe, Szene, Effekt) bei ausgeschaltetem Strom: Strom ein, Befehl merken und ausführen,
  sobald die Lampen wieder erreichbar sind (frühestens nach 4 s, höchstens 25 s; „reachable“ der Bridge hinkt beim Abschalten nach). Der Befehl wird nach 3 s einmal wiederholt.
- Anzeige: ohne Strom gilt die Lampe als aus (kein „nicht erreichbar“); Szenen lassen sich dann nicht speichern.

## Weitere Lampen (ab 0.6)

In der Liste „Weitere Lampen“ lassen sich zusätzliche Hue-Leuchten eintragen, die jeden Lichtbefehl (Ein/Aus, Helligkeit, Weiß, Farbe,
Effekte) mitbekommen, z. B. zwei Deckenlampen ohne eigene Hue-Gruppe. Szenen: Abrufen setzt jede Lampe auf ihren eigenen Zustand
aus der Szene, Speichern schreibt den aktuellen Zustand jeder Lampe. Angezeigt werden die Werte der Hauptlampe.
