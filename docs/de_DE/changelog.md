# Changelog IPX 800 V5

>**Wichtig**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich nur um die Aktualisierung von Dokumentation, Übersetzung oder Text handelt

# Version 1.2.1 – Dezember 2026

- Bestehende Befehle werden bei einem Plugin-Update oder beim Speichern eines Geräts nicht mehr verändert: Ihr angepasster Name, Typ und Aktionstyp (Toggle, Set On, Set Off) bleiben erhalten
- Nur neue Befehle erhalten den im IPX800 V5 definierten Namen und standardmäßig den Aktionstyp Toggle

# Version 1.2.0 – 19.09.2025

- Kompatibilität mit Debian 12 / PHP 8: Absturz des Daemons behoben (Fehler "Non-static method GCE_IPX800V5::get() cannot be called statically")
- Ungültiger HTTP-Header in den an den IPX800 V5 gesendeten Befehlen entfernt

# 27.12.2023

- Start des Daemons behoben

# 22.12.2023

- Fehler im Nachrichtencenter durch einen Tippfehler behoben (slef → self)

# 12.12.2023

- Aktualisierung der Befehlswerte optimiert (vermeidet eine Wartezeit von etwa 2 Minuten bei jeder Aktualisierung)
- Feld Status hinzugefügt

# 19.04.2022 – Erste stabile Version

- Abfrage der Analogwerte behoben

# 22.12.2021 – Beta

- Unterstützung von IPX800 V4, die mit dem IPX800 V5 verbunden sind

# 17.12.2021 – Beta

- On/Off-Befehle für Ein-/Ausgänge hinzugefügt
- On/Off-Status des X-Dimmer hinzugefügt
- Trennung von Status- und Aktionsbefehlen

# 26.11.2021 – Erste Beta-Version

- Steuerung der IO
- Steuerung der Analogwerte
- Erstellung der Presets
