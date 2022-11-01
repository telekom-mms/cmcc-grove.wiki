
# Anforderungen bis 06.09.2022
* Studio-Interface 
  * Übersicht
* MongoDB

# Anforderungen bis 26.09.2022 - Grove Release 1.0
* Redirect bei 404 auf gültige Contentseite 
  * Wenn kein gültiger Eintrag vorhanden, dann: 
    * Slash anfügen oder wegnehmen
    * ID/letztes Segment entfernen
* Studio-Interface 
  * CSV-Export & Import (für Buderus wichtig)
  * Einträge bearbeiten, inkl. bestehende Änderungen an allen Fällen)
  * Einträge manuell anlegen
  * Unterschiedliche Codes: 301, 302, 410
  * Filtern nach Dokumenttyp (CMChannel, COMArticle, COMArticleBlog, COMArticleEvent, COMArticleMedia,  COMArticleNews, CMDownload, COMArticleGlossary,  COMArticleFAQ)
    * Positivliste der Dokumenttypen (z. B. Artikel ja, Bilder nein) -> als Sprint-Boot Property oder vergleichbar (konfigurierbar)
  * Filtern nach Site
  * Flag aktiviert zum vorübergehenden Ausschalten
  * Redaktionelle Notiz
* Bei Contentänderungen automatisch einen Eintrag erzeugen 
  * Änderung des Titels generiert einen Eintrag
  * Änderung des Segments generiert einen Eintrag
  * Auch bei Änderungen am Navigationspfad (umhängen etc.)
  * Änderung des Segments einer übergeordneten Seite generiert einen Eintrag
  * Verschieben zwischen Ordnern
  * Depublikation und Löschen des Dokuments -> Einträge im LegacyUrlTool bleiben erhalten
* Link-Service nur für ausgewählte Clients (Zugriffsschutz auf Link Service)

# Anforderungen bis 01.11.2022 (projektspezifisch) - Grove Release 1.1
* XML-Sitemaps
* Zugriffsschutz von Seiten beachten

# Anforderungen bis xx.11.2022 (projektspezifisch) - Grove Release 1.2
* Redirect bei 404 auf gültige Contentseite 
  * Wenn kein gültiger Eintrag vorhanden, dann: 
    * Weiterleitung auf Suchseite mit vorausgefülltem Suchschlitz auf Basis von altem Titel
    * Webcode/Kurz-URL als weitere URL (Barmer)
* Studio-Interface 
  * Suche ohne Beschränkungen in der Anzahl der Einträge
  * Gelöschte Einträge als CSV-Download
  * Unterschiedliche Rechte: Nur lesen, bearbeiten
  * Webcode/Kurz-URL (Barmer)
  * Flag manuell/automatisch (aktiv, inaktiv setzen): Änderungen nur an manuell angelegten
  * Kopieren/Einfügen/Duplizieren
  * Mehrfachauswahl (um mehrere Einträge auf einmal löschen zu können)
  * Angelegt durch/wann, geändert durch/wann (ggf. nur für Admins sichtbar, DSGVO)
* Einträge aufräumen 
  * Ziel-ID ist ungültig/depubliziert/im Papierkorb
  * Report (LegacyURL-Checker) als Ablage im Dashboard
  * Letzter Zugriff älter als X
* Repository Listener
  * Contextfinder berücksichtigen
