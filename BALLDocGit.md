
Github pages:
 * hosten von statischem Inhalt (fertige HTML Seiten)

 * Push BALL Dokumentation HTML Seiten (c.a. 450 Dateien)
    * Versionierung von binaries scheint zu funktionieren
 * Vorschlag für Hosting der Doku für mehrere Versionen:
    * ball-project.github.io/doc/<versionsnummer>
    * Verlinkung auf Wordpress Seite

Doxygen benutzt wenn nicht anders angegeben Standard-CSS und -Header/-Footer
Diese können durch entsprechende Befehle in Doxyfile_inc überschrieben werden:
 * HTML_HEADER : hier könnte man den Wordpress-Header nachbauen
 * HTML_FOOTER: hier könnte man Wordpress-Footer emulieren
 * HTML_STYLESHEET: wird durch Default-Doxygen ersetzt
 * HTML_ADDITIONAL_STYLESHEET: für zusätzliche Styles zu dem Standard-Doxygen CSS
--> create custom header, footer, stylesheet in ball/doc dir, copy in cmake to build/doc and have thus
correct path in Doxyfile (relevante Funktionen aus wordpress und doxygen im hochgeladenen File)

DOT_FONTNAME: FreeSans now obsolete. Doxygen default: Helvetica => remove setting from Doxyfile_inc.in

Dokumentation für:
 * current_nightly oder current_master
 * current_stable
 * 2 vorherige Versionen?