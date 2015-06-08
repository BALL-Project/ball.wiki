In the following we will create a small application that uses the VIEW library to display a protein from a PDBFile. In essence the required steps are:

 * Create the GUI
 * Load the protein
 * Apply normalization and reconstruct bonds
 * Display the protein.

To understand these steps, a little knowledge about the inner workings of the VIEW library is required.
The main component in every VIEW application is the MainControl. It provides a central hub through which
all other components interact.

```c++
#include <BALL/FORMAT/PDBFile.h>
#include <BALL/KERNEL/system.h>
#include <BALL/STRUCTURE/secondaryStructureProcessor.h>
#include <BALL/VIEW/KERNEL/mainControl.h>
#include <BALL/VIEW/WIDGETS/scene.h>
#include <BALL/VIEW/MODELS/cartoonModel.h>
#include <BALL/VIEW/MODELS/standardColorProcessor.h>

#include <QtGui/QApplication>

BALL::System* importPDBFile(const char* fileName)
{
  BALL::PDBFile infile;
  infile.open(BALL::String(fileName));
  BALL::System* system = new BALL::System(fileName);
  infile >> *system;

  BALL::FragmentDB db("");
  system->apply(db.normalize_names);
  system->apply(db.build_bonds);

  BALL::SecondaryStructureProcessor modProc;
  system->apply(modProc);

  return system;
}

void showPeptideRepresentation(BALL::System* system, BALL::VIEW::MainControl& control)
{
  BALL::VIEW::Scene* scene = new BALL::VIEW::Scene(&control);
  control.setCentralWidget(scene);

  auto& repManager = control.getRepresentationManager();
  auto rep = repManager.createRepresentation();

  rep->setComposite(system);
  rep->setColorProcessor(new BALL::VIEW::SecondaryStructureColorProcessor());
  rep->setModelProcessor(new BALL::VIEW::AddCartoonModel());

  control.update(*rep);

  repManager.focusRepresentation(*rep);
}

int main(int argc, char* argv[]) 
{
  QApplication app(ac, av);
  BALL::VIEW::MainControl control;
  control.registerThis();
  control.setContentSize(300, 300);
  showPeptideRepresentation(importPDBFile(av[1]), control);
  control.show();

  return app.exec();
}
```