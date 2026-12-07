# Plugin GCE IPX800 V5

Mit diesem Plugin steuern Sie einen **IPX800 V5** von GCE Electronics und seine Erweiterungen aus Jeedom: Steuerung der Ausgänge und Rückmeldung der Zustände von Eingängen, Ausgängen und Analogwerten.

# Voraussetzungen

- Ein IPX800 V5, der von Jeedom im lokalen Netzwerk erreichbar ist
- Ein API-Schlüssel, der in der Oberfläche des IPX800 V5 erstellt wurde
- Jeedom V4 unter Debian 11 oder Debian 12 (Plugin-Version 1.2.0 oder höher)

# Plugin-Konfiguration

Aktivieren Sie das Plugin nach der Installation aus dem Market.

- **Abfragefrequenz in Sekunden**: Intervall zwischen zwei Abfragen des IPX800 V5 durch den Daemon (standardmäßig 1 Sekunde). Erhöhen Sie den Wert, um den IPX800 V5 zu entlasten.

> **Wichtig**
>
> Starten Sie den Daemon nach einer Änderung der Frequenz neu, damit sie übernommen wird.

Die Konfigurationsseite zeigt außerdem den Status des Daemons, der die IPX800 V5 regelmäßig abfragt.

# Gerät hinzufügen

Die Geräte finden Sie unter **Plugins > Hausautomationsprotokoll > GCE IPX800V5**. Klicken Sie auf **Hinzufügen** und geben Sie an:

- **Name des IPX800-Geräts**: Name des Geräts in Jeedom
- **Übergeordnetes Objekt**: Objekt, zu dem das Gerät gehört
- **Aktivieren**: aktiviert das Gerät
- **Sichtbar**: zeigt das Gerät auf dem Dashboard an
- **Kategorie**: Kategorien des Geräts
- **IP**: IP-Adresse des IPX800 V5. Verwendet der IPX800 V5 nicht Port 80, hängen Sie den Port an (Beispiel: `192.168.1.1:3552`)
- **API-Schlüssel**: in der Oberfläche des IPX800 V5 erstellter „API Key“

Legen Sie ein Gerät pro IPX800 V5 an.

# Automatische Befehlserstellung

Die Registerkarte **Gerät** bietet vier Gruppen von Kontrollkästchen:

- **Standard-IPX-Befehle**: Relais, Digitaleingänge, Analogeingänge, Open-Collector-Ausgänge des IPX800 V5
- **Standard-IPX800-V4-Befehle**: mit dem IPX800 V5 verbundene IPX800 V4
- **Standard-Objektbefehle**: Ping Watchdog, Thermostat, Zähler
- **Standard-Erweiterungsbefehle**: X-8R, X-8D, X-24D, X-4VR, X-4FP, X-Dimmer, X-PWM, X-THL, X-010V, X-200, X-400. Wählen Sie für jede Erweiterung die Instanz und dann die gewünschten Kanäle (oder **Canal All**).

Beim Speichern des Geräts fragt das Plugin den IPX800 V5 ab und erstellt die entsprechenden Befehle mit den im IPX800 V5 definierten Namen. Aktionsbefehle für Ausgänge werden im Modus **Toggle** erstellt.

> **Hinweis**
>
> Die automatische Erstellung funktioniert nur, wenn der IPX800 V5 antwortet, IP und API-Schlüssel gültig sind und das Element auf dem IPX800 V5 existiert. Beispiel: Wenn Sie X4VR, X4VR 0 und Kanal 1 ankreuzen, werden die Befehle nur erstellt, wenn die Erweiterung X-4VR Nr. 0 auf dem IPX800 V5 angelegt ist.

> **Wichtig**
>
> Seit Version 1.2.1 werden bestehende Befehle beim Speichern des Geräts oder bei einem Plugin-Update nicht mehr verändert: Sie können sie umbenennen und ihren Aktionstyp (Toggle, Set On, Set Off) ändern, ohne Ihre Einstellungen zu verlieren.

> **Wichtig**
>
> Das Abwählen eines Kontrollkästchens löscht die entsprechenden Befehle. Szenarien und virtuelle Geräte, die sie verwenden, müssen angepasst werden.

# Manuelle Befehle

In der Registerkarte **Befehle** können Sie Befehle auch manuell anlegen.

## Info

- **IO**: Zustand eines digitalen Ein-/Ausgangs, mit seiner **IO id**
- **Analog**: Wert eines Analogeingangs, mit seiner **Analog ID**

## Aktion

- **IO**: Steuerung eines Ausgangs, mit seiner **IO id** und dem Aktionstyp:
  - **Toggle**: kehrt den Zustand des Ausgangs um
  - **Set On**: setzt den Ausgang auf 1
  - **Set Off**: setzt den Ausgang auf 0
- **Analog**: weist einer Analogvariable einen **Wert** zu, mit ihrer **Analog id**

Die Kennungen (`_id`) der IO und Analogvariablen sind die der API des IPX800 V5 (`/api/core/io` und `/api/core/ana`).

# Support

Bei Fragen besuchen Sie das [GCE Electronics Forum](https://forum.gce-electronics.com), Kategorie IPX800-Ethernet-Karten.
