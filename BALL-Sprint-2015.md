1. ball_contrib:
   - Baut auf allen Plattformen (release)

2. BALL Qt5 branch (qt5_latest):
   - Baut mit neuem Contrib auf OSX und Linux (Ubuntu-14, CentOS 6 + 7)
   - Baut nicht auf Ubuntu 15 (Linker Problem) und nicht auf Windows (s. auch Punkt 3)
   - Sip unter Windows wird nicht erkannt (möglicherweise ein contrib Problem).
   - BALLView startet auf OSX (Linux nicht getestet, da Docker Images)
   - Folgende Unit Tests schlagen fehl:
      - PoseClustering_test, AssignBondOrderProcessor_test (alle Plattformen)
      - Socket_test (nur Linux, könnte ein Docker Problem sein)
      - CompositeAncestorIteratorTraits_test, CompositeChildcompositeIteratorTraits_test, CompositeIteratorTraits_test
        (Mavericks + Linux, ich habe bereits eine Vorstellung wo das Problem liegt)

3. Build Problem Windows:

   glRendererer.C: glTexImage3D not found ...

   Bei der Umstellung auf Qt5 wurde ja glew entfernt.
   Ich bin hier nicht wirklich Experte, aber ich denke dass hier nun die neuen Qt5 Klassen
   QOpenGLFunctions_X_Y verwendet werden müssten um auf OpenGL Funktionalität zuzugreifen.
   Ich habe das auch ausprobiert (https://github.com/BALL-Project/ball/commit/48cee826e067629056f205e6616de5e790ffb4ce)
   und konnte mit diesen Änderungen BALL auch auf allen Plattformen bauen.
   Allerdings geht mit dieser Änderung BALLView beim Start direkt in einen Segfault (Windows + OSX).
   Die Änderung habe ich deshalb wieder Rückgängig gemacht.
   An dieser Stelle brauchen wir unbedingt Input von den Experten im Qt / OpenGL Feld!

4. BALL-Website
   - Impressum [done]
   - Bilder auf der Startseite überarbeiten  -- Text, Links?
   - Docu/Installationshinweise aktualisieren

5. Plan / Ziele für einen 1.5 Release und Machbarkeit der Probleme für Freitag:
   - Fixen der fehlschlagenden Tests (Machbarkeit: +)
   - BALL auf Ubuntu 15 zum bauen kriegen (Machbarkeit: +)
   - BALL auf Windows zum bauen kriegen.
     Eng damit verknüpft ist die Qt5/OpenGL Fragestellung (Machbarkeit: ?)
   - Herausfinden wie das Packaging funktioniert (Machbarkeit: +)
   - Website anschauen/bewerten/anpassen (Machbarkeit: +)
   - BALLView testen (Machbarkeit: +)
   - ballaxy plugin prüfen (Machbarkeit: -)
   - BALL doxygen Doku wieder ohne CSS bauen (Machbarkeit: +)
   - Verbleibende Aufgaben aufteilen
