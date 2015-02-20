* Donnerstag, 19.02.2015*
 * Vorstellung der einzelnen Entwickler

 * BALL Restrukturierung:
    * Core Bibliothek
    * View
    * Tools und Utilities
       * alle in einem Haupt-Verzeichnis oder noch weitere Aufteilung (z.B. Unterverzeichnisse)
       * wohin mit den Utilities (umbennen in Sandbox)
       * was tun mit den Plugins? Vorschlag Daniel, Andreas: Parallel zu BALLTools, extension-Interface in core.
   * Sicherstellen dass die Installer noch funktionieren (CPack, Windows und Mac Installer): Nicht für core, sondern nur BALLView und BALLTools?
      * Gibt es Alternative zu CPack? Package Maker auf Mac um CPacks zu bauen ist seit 3 Jahren deprecated. Drag'n'Drop Installer bisher nicht funktional
      * Verantwortlicher: Philipp, bisher geschrieben von Andreas, der gerne Philipp hilft
    * Alle in einem Repo, verschiedene cmake Projekte
    * Erlaubt unabhängige Versionierung der Komponenten
    * Abhängingkeiten zwischen den einzelnen Teilen sicherstellen durch CI
    * Aufsplitten der Tests in die 3 Hauptprojekte Ball_core, BALLTools, BALL_view

 * Was tun mit dem Contrib?
    * Als external project in cmake
    * Probleme mit Windows
    * Paketgröße evtl. unnötig groß (lazy contrib)

 * Support für verschiedene Platformen
   * Welche C++ Version: C++11, Probleme nicht Windows Compiler, sondern mit alten Linux-Distros. Seit clang nicht unbedingt problematisch, Cluster/Enterprise Systeme durchaus einige Jahre alt (SL5, Redhat5), Windows wird mit neuen Versionen immer stringenter. BALL hat großes 32/64 bit Problem: alle Schleifen sollten über Position/Index, but size nicht von size_t-Typ, sondern 32bit -> Umstellung nicht trivial (in jeder Schleife ein down
   * Windows: nur noch 64bit Systeme? 32 bit wichtig, da in vielen Firmen (e.g. Böhringer) immer noch 32bit Systeme prevalent.
   * Serialisierung unter 32/64 bit schwer wartbar (Stichwort: XDR)

 * Zuerst Kern v. 2.0 anpassen, der alle diese Abwärtsprobleme löst
 * Andreas legt nahe, auch am Anfang manche mögliche Probleme bzgl. Plugins, Installer etc. zu antizipieren, um spätere Kopfschmerzen zu verringern
 * Festlegen, welche Funktionalität, Algorithmen, ... man weiter pflegen möchte: QuEasy, BALLView, 
   * Thomas soll Teile von BALLView in HTML5 und QTScript reproduzieren
   * In Tübingen keine Expertise für BALLView

 * Unterstützung für Systeme
   * 1x MacOS (Support für aktuelle Version und die Vorherige)
   * 2x Linux
      * 1x Redhat basiert
      * 1x Debian basiert
   * 1x Windows (aktuellste Version?)  --> siehe 32 vs 64 bit Frage

 * Vorgehensweise bzgl. BALL String Klasse
   * Verschiedene Möglichkeit
   * Wartbarkeit vom C++ String mit clang ätzend
   * Ableitung von String muss weg
   * Keine vernünftige Unterstützung von Unicode (Daniel sagt, geht in C++ sowieso nicht): problematisch wenn Unicode-Zeichen im Dateinamen. Oliver sagt, Problem auf Benutzerseite
   * Wechsel auf QString oder Boost?
 * HashMap
   * Umstellen auf Boost UnorderedMap
 * Ableitungen von STL Container müssen verschwinden
   * Anderer Logger, Kapselungen, Entschlacken

* Contrib unter Windows:
   * benötigt aktuell Patches 
   * Probleme für Bison, die manchmal schwer zu finden sind
   * Festlegen, welche Pakete essenziell sind
 * Contrib-Pakete können extern heruntergeladen werden
   * Paket-Website
   * Eigen Website

* Build I
  * Funktionierender Jenkins in Saarbrücken: Linux, MacOS, Windows baut im Prinzip
  * Gibt's auch in Neuer (Matrizen für Kombination verschiedener Konfigurationsoptionen)
  * Build-Homepages ab und zu down
  * In der Zukunft:
     * Weg aus Saarbrücken auf lange Sicht
     * Replikation zwischen Mainz und Tübingen möglich
     * Teilweise auf Cloud anlegen
     * continuous integration
     * Build-Host
        * Docker Skript
     * Build-Server;
        * bisher verschiedene Server
        * kann auch über Asher, Docker oder Vagrant mit standardisierte Buildumgebungen gemacht werden.
        * Docker setzt für jeden frischen Build eine frische VM vom auf und löscht sie anschließend wieder
        * Docker für Windows: Nein, aber Vagrant mit vagrantup
        * Asher vielleicht einfacher, da automatisch? Kosten sekundär
        * Oliver will am liebsten keine lokalen Server und Build-Infrastruktur zusammelegen für OpenMS und BALL
        * Andreas möchte eine Lösung für alle Systeme: z.B. Vagrant
        * Wichtig einfach zu erweitern auf verschiedene Profile zu erweitern
        * Ansprechpartner: Luis und Andreas
 * Umzug vom Repo nach github
 * Website: ZDV Mainz bietet Hosting für Wordpress Seiten an 
   * Automatische Updates und Fixing von Sicherheitslücken

 * *Konsensus*:
   * Allgemeine Zustimmung zu der von Philipp vorgeschlagenen Struktur
   * Abwärtskompatibilität in Version 2.0 sollte so gut wie möglich erhalten bleiben (z.B. für Cluster und Industrie), mit TBD Kompromissen
   * Festlegen auf 3-4 Standardplatformen einigen, diese sicher unterstützen in Core v2.0 die in CI integriert sind
   * Inkrementelle Vorgehensweise
     * Sauberer Kern, der als tar.gz mir make install sauber auf den unterstützten Systemen funktioniert und mit continuous integration funktional gehalten wird
     * Dabei schon bekannte Probleme bzg. Installer etc. eventuell berücksichtigen, wo möglich
   * Was tun mit String und anderen Datenstrukturen, z.B. HashMap?
     * [sollte man mal drüber reden](Core20)
   * Umstellung auf CMAKE 3
   * Umzug des Main-Repos auf Github (Organisatio ball)
      * Bitbucket Repo sollte Github spiegeln, und auf read-only setzen
      * Github accounts verwenden für Website, Doku, ....
   * Wordpress wird in Mainz vom ZDV gehosted und gepflegt
     * BALL-releases auf github, alte bleiben auf aktuellem Server in Saarbrücken
     * Wordpress Seite klein halten und vor allem auf redaktionelle Inhalte reduzieren.
     * Wiki zu Github wenn mit wenig Aufwand machbar
     * Doxygen-Doku auf Github (Charlotta)
     * Bugtracking von trac zu github (per script)
     * Domains aktuell gehören Saarbrücken und müssen migriert werden
     * was tun mit c-dash?
 

[Liste von Dingen, die man für BALL 2.0 prüfen muss](Core20)


*Freitag 20.2.:*

* Ausschließlich 64-bit
* Pro OS maximal 2 Versionen
* Unterstützte Plattformen:
  * OSX
    * Aktuellsten 2 Versionen (aktuell: Mavericks & Yosemite)
  * Linux
    * Ubuntu LTS 14.4 (gcc 4.8)
    * RH 6.5
  * Windows
    * 7 + VS13
    * 8.1 + VS13

* Hosting:
  * Azure:
    * Windows + Linux
    * Ubuntu VM fuer Server:
      * Jenkins Server (großzuegig Speicherplatz planen, min 100G)
      * CDash Server
  * Tuebingen:
    * OSX
 
* Wiki:
  * Private Seiten und Öffentliche Seiten
  * Ginge in Wordpress mit Access Control und Wiki Plugin
  * In github ist visibility abhängig vom Repo Status -> 2 Wikis: ein öffentliches und ein privates
  * trac-dump dumped trac wiki in .wiki file, kann man dann in github importieren (wenn nötig vorher in md konvertieren)

