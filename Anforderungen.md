
# Anforderungen bis 06.09.2022
* Studio-Interface 
  * Übersicht
* MongoDB

# Anforderungen bis 26.09.2022
(Grove Release 1.0)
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

# Anforderungen bis 01.11.2022 (projektspezifisch)
(Grove Release 1.1)
* XML-Sitemaps
* Zugriffsschutz von Seiten beachten

# Anforderungen bis xx.11.2022 (projektspezifisch)
(Grove Release 1.2)
* Redirect bei 404 auf gültige Contentseite 
  * Wenn kein gültiger Eintrag vorhanden, dann: 
    * Weiterleitung auf Suchseite mit vorausgefülltem Suchschlitz auf Basis von altem Titel
    * Webcode/Kurz-URL als weitere URL (Barmer)
* Studio-Interface 
  * Suche ohne Beschränkungen in der Anzahl der Einträge (--> [Ticket #27](https://github.com/T-Systems-MMS/cmcc-grove/issues/27))
  * Gelöschte Einträge als CSV-Download (--> bereits in R1.0 erledigt)
  * Unterschiedliche Rechte: Nur lesen, bearbeiten (--> https://github.com/T-Systems-MMS/cmcc-grove/issues/28)
  * Webcode/Kurz-URL (Barmer) (--> https://github.com/T-Systems-MMS/cmcc-grove/issues/29)
  * Flag manuell/automatisch (aktiv, inaktiv setzen): Änderungen nur an manuell angelegten (--> bereits in R1.0 erledigt)
  * Kopieren/Einfügen/Duplizieren (--> https://github.com/T-Systems-MMS/cmcc-grove/issues/30)
  * Mehrfachauswahl (um mehrere Einträge auf einmal löschen zu können) (--> https://github.com/T-Systems-MMS/cmcc-grove/issues/31)
  * Angelegt durch/wann, geändert durch/wann (ggf. nur für Admins sichtbar, DSGVO) (--> https://github.com/T-Systems-MMS/cmcc-grove/issues/32)
* Einträge aufräumen 
  * Ziel-ID ist ungültig/depubliziert/im Papierkorb (--> https://github.com/T-Systems-MMS/cmcc-grove/issues/33)
  * Report (LegacyURL-Checker) als Ablage im Dashboard (--> https://github.com/T-Systems-MMS/cmcc-grove/issues/34)
  * Letzter Zugriff älter als X (--> https://github.com/T-Systems-MMS/cmcc-grove/issues/35)
* Repository Listener
  * Contextfinder berücksichtigen (--> (?))
