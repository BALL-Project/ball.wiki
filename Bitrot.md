# Bitrot
This page collects code that is most likely to be unmaintained, unsused, not working or simply: bitrotting

 * The following files look like they have been ported over to qt4 by qt3toqt4 and never have been (seriously) touched since.
   The only user is the NMRView application which has about 20 lines of code and had no changes since 2005. It does not compile
   with the current contrib which has Qt3Support disabled.
   * include/BALL/VIEW/WIDGETS/regularData1DWidget.h
   * include/BALL/VIEW/WIDGETS/regularData2DWidget.h
   * include/BALL/MOLVIEW/DIALOGS/openBruker1DFile.h
   * include/BALL/MOLVIEW/DIALOGS/openBruker2DFile.h
   * include/BALL/VIEW/WIDGETS/canvasWidget.h