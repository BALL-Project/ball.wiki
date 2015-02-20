# Adopt-a-Class Project

The Adopt-a-Class project aims at providing complete code documentation and consistent code quality within BALL.
For this purpose it is necessary that many developers participate in auditing our code. For example *you (yes YOU)* could choose
to audit one class per day/week, fix possible problems and update the table below accordingly.

Here is a list of things to check (and *fix*):
* Doxygen Documentation (for a good example see [AddHydrogenProcessor ](http://ball-docs.bioinf.uni-sb.de/devel/d7/de9/classBALL_1_1AddHydrogenProcessor.html))
* Coding Style (e.g. Compiler Warnings, Whitespace / Indention errors, Const-correctness, ...)
* Unit-Tests
* Python Wrapper

The minimum goal should be to provide extensive API documentation for every class in the interface of BALL.

In order to avoid unnecessary duplication of work mark the class you want to work on as "adopted". (Just put it
somewhere in the table)

||= Class Name =||= Documentation =||= Style =||= Unit-Tests =||= Python Wrapper =||
||` BALL::AddHydrogenProcessor `|| done || done || done || nearly done ||
||` BALL::Addition< First, Second, DataType > `|| || || || ||
||` BALL::AdvancedElectrostatic `|| || || || ||
||` BALL::AmberBend `|| || || || ||
||` BALL::AmberEvaluation `|| || || || ||
||` BALL::AmberFF `|| || || || ||
||` BALL::AmberFF::Default `|| || || || ||
||` BALL::AmberFF::Option `|| || || || ||
||` BALL::AmberNonBonded `|| || || || ||
||` BALL::AmberStretch `|| || || || ||
||` BALL::AmberTorsion `|| || || || ||
||` BALL::AmberTorsion::SingleAmberTorsion `|| || || || ||
||` BALL::AmiraMeshFile `|| || || || ||
||` BALL::AnisotropyShiftProcessor `|| || || || ||
||` BALL::AntechamberFile `|| || || || ||
||` BALL::AromaticBondsPredicate `|| || || || ||
||` BALL::AromaticityProcessor `|| || || || ||
||` BALL::AromaticityProcessor::Default `|| || || || ||
||` BALL::AromaticityProcessor::Option `|| || || || ||
||` BALL::AromaticRingStacking `|| || || || ||
||` BALL::AromaticRingStacking::Default `|| || || || ||
||` BALL::AromaticRingStacking::Option `|| || || || ||
||` BALL::AssignBaseProcessor `|| || || || ||
||` BALL::AssignBondOrderProcessor `|| || || || ||
||` BALL::AssignBondOrderProcessor::Algorithm `|| || || || ||
||` BALL::AssignBondOrderProcessor::Default `|| || || || ||
||` BALL::AssignBondOrderProcessor::Option `|| || || || ||
||` BALL::AssignChargeProcessor `|| || || || ||
||` BALL::AssignRadiusProcessor `|| || || || ||
||` BALL::AssignTypeNameProcessor `|| || || || ||
||` BALL::AssignTypeProcessor `|| || || || ||
||` BALL::AStarBondOrderStrategy `|| || || || ||
||` BALL::AStarBondOrderStrategy::Default `|| || || || ||
||` BALL::AStarBondOrderStrategy::Heuristic `|| || || || ||
||` BALL::AStarBondOrderStrategy::Option `|| || || || ||
||` BALL::Atom `|| || || || ||
||` BALL::Atom::BondIteratorTraits `|| || || || ||
||` BALL::AtomBijection `|| || || || ||
||` BALL::AtomContainer `|| || || || ||
||` BALL::AtomContainerIteratorTraits `|| || || || ||
||` BALL::AtomicPolarizabilities `|| || || || ||
||` BALL::AtomInformationContent `|| || || || ||
||` BALL::AtomIteratorTraits `|| || || || ||
||` BALL::AtomNamePredicate `|| || || || ||
||` BALL::AtomTypePredicate `|| || || || ||
||` BALL::AtomTyper `|| || || || ||
||` BALL::AtomTypes `|| || || || ||
||` BALL::AtomVector `|| || || || ||
||` BALL::AutoDeletable `|| || || || ||
||` BALL::AxialPredicate `|| || || || ||
||` BALL::BackBonePredicate `|| || || || ||
||` BALL::BalabanIndexJ `|| || || || ||
||` BALL::BALLPlugin `|| || || || ||
||` BALL::BaseIterator< Container, DataType, Position, Traits > `|| || || || ||
||` BALL::BendComponent `|| || || || ||
||` BALL::BidirectionalIterator< Container, DataType, Position, Traits > `|| || || || ||
||` BALL::BinaryFileAdaptor< T > `|| || || || ||
||` BALL::BinaryFunctor< FirstArgumentType, SecondArgumentType, ResultType > `|| || || || ||
||` BALL::BinaryPredicate< T1, T2 > `|| || || || ||
||` BALL::BinaryProcessor< T1, T2 > `|| || || || ||
||` BALL::BindingPocketProcessor `|| || || || ||
||` BALL::BindingPocketProcessor::Default `|| || || || ||
||` BALL::BindingPocketProcessor::Option `|| || || || ||
||` BALL::BindingPocketProcessor::Sphere_ `|| || || || ||
||` BALL::BindingPocketProcessor::SphereComparator_ `|| || || || ||
||` BALL::Bit `|| || || || ||
||` BALL::Bit::IllegalOperation `|| || || || ||
||` BALL::BitVector `|| || || || ||
||` BALL::Bond `|| || || || ||
||` BALL::Bond::NotBound `|| || || || ||
||` BALL::BondOrderAssignment `|| || || || ||
||` BALL::BondOrderAssignmentStrategy `|| || || || ||
||` BALL::BondPolarizabilities `|| || || || ||
||` BALL::BoundingBoxProcessor `|| done || done || done || done ||
||` BALL::BranchAndBoundBondOrderStrategy `|| || || || ||
||` BALL::BranchAndBoundBondOrderStrategy::Default `|| || || || ||
||` BALL::BranchAndBoundBondOrderStrategy::Option `|| || || || ||
||` BALL::Bruker1DFile `|| || || || ||
||` BALL::Bruker2DFile `|| || || || ||
||` BALL::BuildBondsProcessor `|| || || || ||
||` BALL::BuildBondsProcessor::Default `|| || || || ||
||` BALL::BuildBondsProcessor::Option `|| || || || ||
||` BALL::BurialDepth `|| || || || ||
||` BALL::BuriedPolar `|| || || || ||
||` BALL::BuriedPolar::Default `|| || || || ||
||` BALL::BuriedPolar::Option `|| || || || ||
||` BALL::CanonicalMD `|| || || || ||
||` BALL::CanonicalMD::AuxFactors `|| || || || ||
||` BALL::CCP4File `|| || || || ||
||` BALL::Chain `|| || || || ||
||` BALL::ChainIteratorTraits `|| || || || ||
||` BALL::ChainPredicate `|| || || || ||
||` BALL::ChargePredicate `|| || || || ||
||` BALL::ChargeRuleProcessor `|| || || || ||
||` BALL::CharmmBend `|| || || || ||
||` BALL::CharmmEEF1 `|| || || || ||
||` BALL::CharmmEEF1::Data `|| || || || ||
||` BALL::CharmmEEF1::Values `|| || || || ||
||` BALL::CharmmFF `|| || || || ||
||` BALL::CharmmFF::Default `|| || || || ||
||` BALL::CharmmFF::Option `|| || || || ||
||` BALL::CharmmImproperTorsion `|| || || || ||
||` BALL::CharmmNonBonded `|| || || || ||
||` BALL::CharmmStretch `|| || || || ||
||` BALL::CharmmTorsion `|| || || || ||
||` BALL::CharmmTorsion::SingleCharmmTorsion `|| || || || ||
||` BALL::CHPI `|| || || || ||
||` BALL::CHPI::AromaticRing `|| || || || ||
||` BALL::CHPI::CHGroup `|| || || || ||
||` BALL::CHPI::Default `|| || || || ||
||` BALL::CHPI::Option `|| || || || ||
||` BALL::CHPISlick `|| || || || ||
||` BALL::CHPISlick::AromaticRing `|| || || || ||
||` BALL::CHPISlick::CHGroup `|| || || || ||
||` BALL::CHPISlick::Default `|| || || || ||
||` BALL::CHPISlick::Option `|| || || || ||
||` BALL::CIFFile `|| || || || ||
||` BALL::CIFFile::Datablock `|| || || || ||
||` BALL::CIFFile::Datacontent `|| || || || ||
||` BALL::CIFFile::Item `|| || || || ||
||` BALL::CIFFile::SaveFrame `|| || || || ||
||` BALL::CIFFile::State `|| || || || ||
||` BALL::ClaverieParameter `|| || || || ||
||` BALL::ClearChargeProcessor `|| || || || ||
||` BALL::ClearRadiusProcessor `|| || || || ||
||` BALL::ClearShiftProcessor `|| || || || ||
||` BALL::Client `|| || || || ||
||` BALL::Client::InvalidClient `|| || || || ||
||` BALL::Client::NoPersistentObject `|| || || || ||
||` BALL::CommandlineParser `|| || || || ||
||` BALL::Comparator< T > `|| || || || ||
||` BALL::ComposedEnergyProcessor `|| || || || ||
||` BALL::Composite `|| || || || ||
||` BALL::Composite::AncestorIteratorTraits `|| || || || ||
||` BALL::Composite::ChildCompositeIteratorTraits `|| || || || ||
||` BALL::Composite::CompositeIteratorTraits `|| || || || ||
||` BALL::CompositeIteratorTraits `|| || || || ||
||` BALL::Conformation `|| || || || ||
||` BALL::Conformation4C1Predicate `|| || || || ||
||` BALL::ConformationSet `|| || || || ||
||` BALL::ConjugateGradientMinimizer `|| || || || ||
||` BALL::ConjugateGradientMinimizer::Default `|| || || || ||
||` BALL::ConjugateGradientMinimizer::Option `|| || || || ||
||` BALL::ConnectedComponentsProcessor `|| || || || ||
||` BALL::ConnectedToPredicate `|| || || || ||
||` BALL::ConnectedToPredicate::CTPNode `|| || || || ||
||` BALL::ConnectedToPredicate::CTPNode::greater_ `|| || || || ||
||` BALL::ConnectivityBase `|| || || || ||
||` BALL::Constant `|| || || || ||
||` BALL::ConstantFunction< constant_template > `|| || || || ||
||` BALL::ConstBidirectionalIterator< Container, DataType, Position, Traits > `|| || || || ||
||` BALL::ConstBinaryProcessor< T1, T2 > `|| || || || ||
||` BALL::ConstForwardIterator< Container, DataType, Position, Traits > `|| || || || ||
||` BALL::Constraint `|| || || || ||
||` BALL::ConstRandomAccessIterator< Container, DataType, Position, Traits > `|| || || || ||
||` BALL::ConstUnaryProcessor< T > `|| || || || ||
||` BALL::CosineTorsion `|| || || || ||
||` BALL::CosineTorsion::Data `|| || || || ||
||` BALL::CosineTorsion::SingleData `|| || || || ||
||` BALL::CosineTorsion::SingleValues `|| || || || ||
||` BALL::CosineTorsion::Values `|| || || || ||
||` BALL::CreateSpectrumProcessor `|| || || || ||
||` BALL::CrystalGenerator `|| || || || ||
||` BALL::CrystalInfo `|| || || || ||
||` BALL::CrystalInfo::Default `|| || || || ||
||` BALL::CrystalInfo::Option `|| || || || ||
||` BALL::CubicFunction< Function, DataType > `|| || || || ||
||` BALL::CubicSpline1D `|| || || || ||
||` BALL::CubicSpline2D `|| || || || ||
||` BALL::DCDFile `|| || || || ||
||` BALL::Density `|| || || || ||
||` BALL::Descriptor `|| || || || ||
||` BALL::DifferentiableScoringFunction `|| || || || ||
||` BALL::DiffGridBasedScoring `|| || || || ||
||` BALL::Directory `|| || || || ||
||` BALL::DisulfidBondProcessor `|| || || || ||
||` BALL::Division< First, Second, DataType > `|| || || || ||
||` BALL::DNAMutator `|| || || || ||
||` BALL::DockingAlgorithm `|| || || || ||
||` BALL::DockProblem `|| || || || ||
||` BALL::DockResult `|| || || || ||
||` BALL::DockResult::Compare_ `|| || || || ||
||` BALL::DockResult::Scoring_ `|| || || || ||
||` BALL::DockResultFile `|| || || || ||
||` BALL::DoubleBondsPredicate `|| || || || ||
||` BALL::DoubleGene `|| || || || ||
||` BALL::DoubleParameter `|| || || || ||
||` BALL::DoubleTraits `|| || || || ||
||` BALL::DSN6File `|| || || || ||
||` BALL::EdgeItem< Node, Edge > `|| || || || ||
||` BALL::EFShiftProcessor `|| || || || ||
||` BALL::Electrostatic `|| || || || ||
||` BALL::ElectrostaticPotentialCalculator `|| || || || ||
||` BALL::ElectrostaticPotentialCalculator::Default `|| || || || ||
||` BALL::ElectrostaticPotentialCalculator::Option `|| || || || ||
||` BALL::Element `|| || || || ||
||` BALL::ElementPredicate `|| || || || ||
||` BALL::Embeddable `|| || || || ||
||` BALL::EmpiricalHSShiftProcessor `|| || || || ||
||` BALL::EmpiricalHSShiftProcessor::Default `|| || || || ||
||` BALL::EmpiricalHSShiftProcessor::Option `|| || || || ||
||` BALL::EmpiricalHSShiftProcessor::PropertiesForShift_ `|| || || || ||
||` BALL::EmpiricalHSShiftProcessor::ShiftHyperSurface_ `|| || || || ||
||` BALL::EnergeticEvaluation `|| || || || ||
||` BALL::EnergyMinimizer `|| || || || ||
||` BALL::EnergyMinimizer::Default `|| || || || ||
||` BALL::EnergyMinimizer::Option `|| || || || ||
||` BALL::EnergyProcessor `|| || || || ||
||` BALL::Enumerator< Container, SiteIterator, Variant > `|| || || || ||
||` BALL::Enumerator< Container, SiteIterator, Variant >::IteratorTraits_ `|| || || || ||
||` BALL::EnumeratorIndex `|| || || || ||
||` BALL::EnumeratorIndex::IncompatibleIndex `|| || || || ||
||` BALL::EvolutionaryDocking `|| || || || ||
||` BALL::EvolutionaryDocking::Default `|| || || || ||
||` BALL::EvolutionaryDocking::Option `|| || || || ||
||` BALL::Exception::BufferOverflow `|| || || || ||
||` BALL::Exception::CUDAError `|| || || || ||
||` BALL::Exception::DivisionByZero `|| || || || ||
||` BALL::Exception::FileNotFound `|| || || || ||
||` BALL::Exception::FormatUnsupported `|| || || || ||
||` BALL::Exception::GeneralException `|| || || || ||
||` BALL::Exception::GlobalExceptionHandler `|| || || || ||
||` BALL::Exception::IllegalPosition `|| || || || ||
||` BALL::Exception::IllegalSelfOperation `|| || || || ||
||` BALL::Exception::IllegalTreeOperation `|| || || || ||
||` BALL::Exception::IncompatibleIterators `|| || || || ||
||` BALL::Exception::IndexOverflow `|| || || || ||
||` BALL::Exception::IndexUnderflow `|| || || || ||
||` BALL::Exception::InvalidArgument `|| || || || ||
||` BALL::Exception::InvalidFormat `|| || || || ||
||` BALL::Exception::InvalidIterator `|| || || || ||
||` BALL::Exception::InvalidOption `|| || || || ||
||` BALL::Exception::InvalidRange `|| || || || ||
||` BALL::Exception::InvalidSize `|| || || || ||
||` BALL::Exception::NoBufferAvailable `|| || || || ||
||` BALL::Exception::NotImplemented `|| || || || ||
||` BALL::Exception::NotInitialized `|| || || || ||
||` BALL::Exception::NullPointer `|| || || || ||
||` BALL::Exception::OutOfGrid `|| || || || ||
||` BALL::Exception::OutOfMemory `|| || || || ||
||` BALL::Exception::OutOfRange `|| || || || ||
||` BALL::Exception::ParseError `|| || || || ||
||` BALL::Exception::Postcondition `|| || || || ||
||` BALL::Exception::Precondition `|| || || || ||
||` BALL::Exception::SizeUnderflow `|| || || || ||
||` BALL::Exception::TooManyBonds `|| || || || ||
||` BALL::Exception::TooManyErrors `|| || || || ||
||` BALL::Experiment< PeakListType > `|| || || || ||
||` BALL::Expression `|| || || || ||
||` BALL::ExpressionParser `|| || || || ||
||` BALL::ExpressionParser::State `|| || || || ||
||` BALL::ExpressionParser::SyntaxTree `|| || || || ||
||` BALL::ExpressionPredicate `|| || || || ||
||` BALL::ExpressionTree `|| || || || ||
||` BALL::Factory< T > `|| || || || ||
||` BALL::FalsePredicate `|| || || || ||
||` BALL::FDPB `|| || || || ||
||` BALL::FDPB::Boundary `|| || || || ||
||` BALL::FDPB::ChargeDistribution `|| || || || ||
||` BALL::FDPB::Default `|| || || || ||
||` BALL::FDPB::DielectricSmoothing `|| || || || ||
||` BALL::FDPB::FastAtomStruct `|| || || || ||
||` BALL::FDPB::Option `|| || || || ||
||` BALL::FermiBaseFunction `|| || || || ||
||` BALL::File `|| || || || ||
||` BALL::File::CannotWrite `|| || || || ||
||` BALL::FileSystem `|| || || || ||
||` BALL::FlexDefinition `|| || || || ||
||` BALL::FlexibleMolecule `|| || || || ||
||` BALL::FloatTraits `|| || || || ||
||` BALL::ForceField `|| || || || ||
||` BALL::ForceFieldComponent `|| || || || ||
||` BALL::ForceFieldEvaluation `|| || || || ||
||` BALL::ForceFieldParameters `|| || || || ||
||` BALL::FormalCharge `|| || || || ||
||` BALL::ForwardIterator< Container, DataType, Position, Traits > `|| || || || ||
||` BALL::FPTBondOrderStrategy `|| || || || ||
||` BALL::FPTBondOrderStrategy::AdditionalBagProperties_ `|| || || || ||
||` BALL::FPTBondOrderStrategy::Assignment_ `|| || || || ||
||` BALL::FPTBondOrderStrategy::BackTrackingState_ `|| || || || ||
||` BALL::FPTBondOrderStrategy::ComputingData_ `|| || || || ||
||` BALL::FPTBondOrderStrategy::Default `|| || || || ||
||` BALL::FPTBondOrderStrategy::DPBackTracking_ `|| || || || ||
||` BALL::FPTBondOrderStrategy::DPBackTracking_::StateComparator_ `|| || || || ||
||` BALL::FPTBondOrderStrategy::DPBackTrackingCombiner_ `|| || || || ||
||` BALL::FPTBondOrderStrategy::DPConfig_ `|| || || || ||
||` BALL::FPTBondOrderStrategy::DPJoinMapComparator_ `|| || || || ||
||` BALL::FPTBondOrderStrategy::DPTable_ `|| || || || ||
||` BALL::FPTBondOrderStrategy::EdgeComparator_ `|| || || || ||
||` BALL::FPTBondOrderStrategy::FPTBondOrderAssignment_ `|| || || || ||
||` BALL::FPTBondOrderStrategy::Option `|| || || || ||
||` BALL::Fragment `|| || || || ||
||` BALL::FragmentationalSolvation `|| || || || ||
||` BALL::FragmentDB `|| || || || ||
||` BALL::FragmentDB::BuildBondsProcessor `|| || || || ||
||` BALL::FragmentDB::BuildBondsProcessor::Connection `|| || || || ||
||` BALL::FragmentDB::NoFragmentNode `|| || || || ||
||` BALL::FragmentDB::NormalizeNamesProcessor `|| || || || ||
||` BALL::FragmentDistanceCollector `|| || || || ||
||` BALL::FragmentIteratorTraits `|| || || || ||
||` BALL::FresnoTypes `|| || || || ||
||` BALL::GAFFCESParser `|| || || || ||
||` BALL::GAFFCESParser::APSMatcher `|| || || || ||
||` BALL::GAFFCESParser::APSMatcher::APSTerm `|| || || || ||
||` BALL::GAFFCESParser::CESelementConnectionPredicate `|| || || || ||
||` BALL::GAFFCESParser::CESelementPredicate `|| || || || ||
||` BALL::GAFFCESParser::CESPredicate `|| || || || ||
||` BALL::GAFFCESParser::CESwildcardsConnectionPredicate `|| || || || ||
||` BALL::GAFFCESParser::CESwildcardsPredicate `|| || || || ||
||` BALL::GAFFCESParser::State `|| || || || ||
||` BALL::GAFFCESParser::TruePredicate `|| || || || ||
||` BALL::GAFFTypeProcessor `|| || || || ||
||` BALL::GAFFTypeProcessor::Default `|| || || || ||
||` BALL::GAFFTypeProcessor::Option `|| || || || ||
||` BALL::GAFFTypeProcessor::TypeDefinition `|| || || || ||
||` BALL::GAMESSDatFile `|| || || || ||
||` BALL::GAMESSDatFile::block `|| || || || ||
||` BALL::GAMESSDatFile::State `|| || || || ||
||` BALL::GAMESSLogFile `|| || || || ||
||` BALL::GAMESSLogFile::State `|| || || || ||
||` BALL::GeneralizedBornModel `|| || || || ||
||` BALL::GeneralizedBornModel::Default `|| || || || ||
||` BALL::GeneralizedBornModel::GBParameters `|| || || || ||
||` BALL::GeneralizedBornModel::Option `|| || || || ||
||` BALL::GenericGene `|| || || || ||
||` BALL::GenericMolFile `|| || || || ||
||` BALL::GenericParameter `|| || || || ||
||` BALL::GeneticAlgorithm `|| || || || ||
||` BALL::GeneticIndividual `|| || || || ||
||` BALL::GeometricCenterProcessor `|| || || || ||
||` BALL::GeometricFit `|| || || || ||
||` BALL::GeometricFit::Default `|| || || || ||
||` BALL::GeometricFit::Option `|| || || || ||
||` BALL::GeometricFit::Peak_ `|| || || || ||
||` BALL::GeometricFit::RotationAngles_ `|| || || || ||
||` BALL::GlobalInitializer `|| || || || ||
||` BALL::Gradient `|| || || || ||
||` BALL::GRAPH::EditableEdgeCopier< Graph1, Graph2 > `|| || || || ||
||` BALL::GRAPH::EditableVertexCopier< Graph1, Graph2 > `|| || || || ||
||` BALL::GRAPH::GraphTraits< Graph > `|| || || || ||
||` BALL::GRAPH::IllegalStateException `|| || || || ||
||` BALL::GRAPH::PostOrderFolding< Tree, From, To, Functor > `|| || || || ||
||` BALL::GRAPH::UnconnectedGraphException `|| || || || ||
||` BALL::GRAPH::UndoEliminateOperation< UndirectedGraph > `|| || || || ||
||` BALL::GraphEdge< Vertex, Edge, Face > `|| || || || ||
||` BALL::GraphFace< Vertex, Edge, Face > `|| || || || ||
||` BALL::GraphTriangle< Vertex, Edge, Face > `|| || || || ||
||` BALL::GraphVertex< Vertex, Edge, Face > `|| || || || ||
||` BALL::GridAnalysis `|| || || || ||
||` BALL::GridBasedScoring `|| || || || ||
||` BALL::GridBasedScoring::Default `|| || || || ||
||` BALL::GridBasedScoring::GridSetsResult `|| || || || ||
||` BALL::GridBasedScoring::Option `|| || || || ||
||` BALL::GridedMM `|| || || || ||
||` BALL::GridedPLP `|| || || || ||
||` BALL::HaighMallionShiftProcessor `|| || || || ||
||` BALL::HashFunction< T > `|| || || || ||
||` BALL::HashGrid3< Item > `|| || || || ||
||` BALL::HashGrid3< Item >::BoxIteratorTraits `|| || || || ||
||` BALL::HashGridBox3< Item > `|| || || || ||
||` BALL::HashGridBox3< Item >::BoxIteratorTraits `|| || || || ||
||` BALL::HashGridBox3< Item >::DataIteratorTraits `|| || || || ||
||` BALL::HashMap< Key, T > `|| || || || ||
||` BALL::HashMap< Key, T >::IllegalKey `|| || || || ||
||` BALL::HashSet< Key > `|| || || || ||
||` BALL::HashSet< Key >::IllegalKey `|| || || || ||
||` BALL::HashSet< Key >::IteratorTraits `|| || || || ||
||` BALL::HashSet< Key >::Node `|| || || || ||
||` BALL::HBondProcessor `|| || || || ||
||` BALL::HBondProcessor::Default `|| || || || ||
||` BALL::HBondProcessor::HBond `|| || || || ||
||` BALL::HBondProcessor::Option `|| || || || ||
||` BALL::HBondProcessor::PredictionMethod `|| || || || ||
||` BALL::HBondProcessor::ResidueData `|| || || || ||
||` BALL::HBondShiftProcessor `|| || || || ||
||` BALL::HINFile `|| || || || ||
||` BALL::HybridisationProcessor `|| || || || ||
||` BALL::HybridisationProcessor::AtomNames_ `|| || || || ||
||` BALL::HybridisationProcessor::Default `|| || || || ||
||` BALL::HybridisationProcessor::Elements_ `|| || || || ||
||` BALL::HybridisationProcessor::Method `|| || || || ||
||` BALL::HybridisationProcessor::Option `|| || || || ||
||` BALL::HydrogenBond `|| || || || ||
||` BALL::HydrogenBond::Default `|| || || || ||
||` BALL::HydrogenBond::Option `|| || || || ||
||` BALL::HydrogenBondSlick `|| || || || ||
||` BALL::HydrogenBondSlick::Default `|| || || || ||
||` BALL::HydrogenBondSlick::Option `|| || || || ||
||` BALL::HydrophobicVdWSurface `|| || || || ||
||` BALL::ILPBondOrderStrategy `|| || || || ||
||` BALL::IMGDock `|| || || || ||
||` BALL::IMGDock::Default `|| || || || ||
||` BALL::IMGDock::Option `|| || || || ||
||` BALL::INIFile `|| || || || ||
||` BALL::INIFile::IteratorTraits_ `|| || || || ||
||` BALL::INIFile::Section `|| || || || ||
||` BALL::InRingPredicate `|| || || || ||
||` BALL::JCAMPFile `|| || || || ||
||` BALL::JCAMPFile::JCAMPValue `|| || || || ||
||` BALL::JohnsonBoveyShiftProcessor `|| || || || ||
||` BALL::JohnsonBoveyShiftProcessor::Ring `|| || || || ||
||` BALL::KCFFile `|| || || || ||
||` BALL::Kekuliser `|| || || || ||
||` BALL::Kekuliser::AtomInfo `|| || || || ||
||` BALL::KernelPredicate< T > `|| || || || ||
||` BALL::KernelPredicate< Atom > `|| || || || ||
||` BALL::KernelPredicate< Chain > `|| || || || ||
||` BALL::KernelPredicate< Fragment > `|| || || || ||
||` BALL::KernelPredicate< Molecule > `|| || || || ||
||` BALL::KernelPredicate< Protein > `|| || || || ||
||` BALL::KernelPredicate< Residue > `|| || || || ||
||` BALL::KGreedyBondOrderStrategy `|| || || || ||
||` BALL::KGreedyBondOrderStrategy::Default `|| || || || ||
||` BALL::KGreedyBondOrderStrategy::Option `|| || || || ||
||` BALL::LennardJones `|| || || || ||
||` BALL::LennardJones::Data `|| || || || ||
||` BALL::LennardJones::Values `|| || || || ||
||` BALL::Limits< T > `|| || || || ||
||` BALL::Limits< bool > `|| || || || ||
||` BALL::Limits< char > `|| || || || ||
||` BALL::Limits< double > `|| || || || ||
||` BALL::Limits< float > `|| || || || ||
||` BALL::Limits< int > `|| || || || ||
||` BALL::Limits< long > `|| || || || ||
||` BALL::Limits< short > `|| || || || ||
||` BALL::Limits< signed char > `|| || || || ||
||` BALL::Limits< unsigned char > `|| || || || ||
||` BALL::Limits< unsigned int > `|| || || || ||
||` BALL::Limits< unsigned long > `|| || || || ||
||` BALL::Limits< unsigned short > `|| || || || ||
||` BALL::LinearBaseFunction `|| || || || ||
||` BALL::LineBasedFile `|| || || || ||
||` BALL::LineSearch `|| || || || ||
||` BALL::Lipophilic `|| || || || ||
||` BALL::Lipophilic::Default `|| || || || ||
||` BALL::Lipophilic::Option `|| || || || ||
||` BALL::List< Value > `|| || || || ||
||` BALL::LogP `|| || || || ||
||` BALL::LogStream `|| || || || ||
||` BALL::LogStreamBuf `|| || || || ||
||` BALL::LogStreamBuf::LoglineStruct `|| || || || ||
||` BALL::LogStreamBuf::StreamStruct `|| || || || ||
||` BALL::LogStreamNotifier `|| || || || ||
||` BALL::LongDoubleTraits `|| || || || ||
||` BALL::Mainframe `|| || || || ||
||` BALL::MeanAtomInformationContent `|| || || || ||
||` BALL::MicroCanonicalMD `|| || || || ||
||` BALL::MicroCanonicalMD::AuxFactors `|| || || || ||
||` BALL::MMFF94 `|| || || || ||
||` BALL::MMFF94::Default `|| || || || ||
||` BALL::MMFF94::Option `|| || || || ||
||` BALL::MMFF94AtomType `|| || || || ||
||` BALL::MMFF94AtomTypeEquivalences `|| || || || ||
||` BALL::MMFF94AtomTyper `|| || || || ||
||` BALL::MMFF94AtomTyper::AromaticType `|| || || || ||
||` BALL::MMFF94AtomTypes `|| || || || ||
||` BALL::MMFF94BendParameters `|| || || || ||
||` BALL::MMFF94ChargeProcessor `|| || || || ||
||` BALL::MMFF94ESParameters `|| || || || ||
||` BALL::MMFF94NonBonded `|| || || || ||
||` BALL::MMFF94NonBonded::NonBondedPairData `|| || || || ||
||` BALL::MMFF94OutOfPlaneBend `|| || || || ||
||` BALL::MMFF94OutOfPlaneBend::OutOfPlaneBend `|| || || || ||
||` BALL::MMFF94ParametersBase `|| || || || ||
||` BALL::MMFF94PlaneParameters `|| || || || ||
||` BALL::MMFF94StretchBend `|| || || || ||
||` BALL::MMFF94StretchBend::Bend `|| || || || ||
||` BALL::MMFF94StretchBend::Stretch `|| || || || ||
||` BALL::MMFF94StretchBend::StretchBend `|| || || || ||
||` BALL::MMFF94StretchBendParameters `|| || || || ||
||` BALL::MMFF94StretchParameters `|| || || || ||
||` BALL::MMFF94StretchParameters::BondData `|| || || || ||
||` BALL::MMFF94StretchParameters::EmpiricalBondData `|| || || || ||
||` BALL::MMFF94Torsion `|| || || || ||
||` BALL::MMFF94Torsion::Torsion `|| || || || ||
||` BALL::MMFF94TorsionParameters `|| || || || ||
||` BALL::MMFF94VDWParameters `|| || || || ||
||` BALL::MMFF94VDWParameters::VDWEntry `|| || || || ||
||` BALL::MMScoring `|| || || || ||
||` BALL::MOL2File `|| || || || ||
||` BALL::MOL2File::AtomStruct `|| || || || ||
||` BALL::MOL2File::BondStruct `|| || || || ||
||` BALL::MOL2File::CommentStruct `|| || || || ||
||` BALL::MOL2File::MoleculeStruct `|| || || || ||
||` BALL::MOL2File::SetStruct `|| || || || ||
||` BALL::MOL2File::SubstructureStruct `|| || || || ||
||` BALL::MolDB `|| || || || ||
||` BALL::MolDB::VendorInfo `|| || || || ||
||` BALL::MolecularDynamics `|| || || || ||
||` BALL::MolecularDynamics::Default `|| || || || ||
||` BALL::MolecularDynamics::Option `|| || || || ||
||` BALL::MolecularGraph `|| || || || ||
||` BALL::MolecularInformation `|| || || || ||
||` BALL::MolecularInteractions `|| || || || ||
||` BALL::MolecularSimilarity `|| || || || ||
||` BALL::MolecularWeight `|| || || || ||
||` BALL::Molecule `|| || || || ||
||` BALL::MoleculeIteratorTraits `|| || || || ||
||` BALL::MoleculeObjectCreator `|| || || || ||
||` BALL::MoleculePredicate `|| || || || ||
||` BALL::MOLFile `|| || || || ||
||` BALL::MOLFile::AtomStruct `|| || || || ||
||` BALL::MOLFile::BondStruct `|| || || || ||
||` BALL::MOLFile::CountsStruct `|| || || || ||
||` BALL::MOLFile::Property `|| || || || ||
||` BALL::MolFileFactory `|| || || || ||
||` BALL::MOPACInputFile `|| || || || ||
||` BALL::MOPACOutputFile `|| || || || ||
||` BALL::MPISupport `|| || || || ||
||` BALL::MutableConstant< DataType > `|| || || || ||
||` BALL::MutablePower< Function, DataType > `|| || || || ||
||` BALL::Mutator `|| || || || ||
||` BALL::NamedProperty `|| || || || ||
||` BALL::NegativePolarVdWSurface `|| || || || ||
||` BALL::NegativeVdWSurface `|| || || || ||
||` BALL::NMRStarFile `|| || || || ||
||` BALL::NMRStarFile::BALLToBMRBMapper `|| || || || ||
||` BALL::NMRStarFile::EntryInformation `|| || || || ||
||` BALL::NMRStarFile::MolecularSystem `|| || || || ||
||` BALL::NMRStarFile::MolecularSystem::ChemicalUnit `|| || || || ||
||` BALL::NMRStarFile::MolecularSystem::RelatedDB `|| || || || ||
||` BALL::NMRStarFile::MonomericPolymer `|| || || || ||
||` BALL::NMRStarFile::MonomericPolymer::HomologDB `|| || || || ||
||` BALL::NMRStarFile::NMRAtomData `|| || || || ||
||` BALL::NMRStarFile::NMRAtomDataSet `|| || || || ||
||` BALL::NMRStarFile::NMRSpectrometer `|| || || || ||
||` BALL::NMRStarFile::Sample `|| || || || ||
||` BALL::NMRStarFile::Sample::Component `|| || || || ||
||` BALL::NMRStarFile::SampleCondition `|| || || || ||
||` BALL::NMRStarFile::ShiftReferenceElement `|| || || || ||
||` BALL::NMRStarFile::ShiftReferenceSet `|| || || || ||
||` BALL::NodeItem< Node, Edge > `|| || || || ||
||` BALL::NonpolarSolvation `|| || || || ||
||` BALL::NonpolarSolvation::Default `|| || || || ||
||` BALL::NonpolarSolvation::Option `|| || || || ||
||` BALL::NucleicAcid `|| || || || ||
||` BALL::NucleicAcidIteratorTraits `|| || || || ||
||` BALL::NucleicAcidPredicate `|| || || || ||
||` BALL::Nucleotide `|| || || || ||
||` BALL::NucleotideIteratorTraits `|| || || || ||
||` BALL::NucleotideMapping `|| || || || ||
||` BALL::NucleotidePredicate `|| || || || ||
||` BALL::NumberOfAromaticAtoms `|| || || || ||
||` BALL::NumberOfAromaticBonds `|| || || || ||
||` BALL::NumberOfAtoms `|| || || || ||
||` BALL::NumberOfBonds `|| || || || ||
||` BALL::NumberOfBondsPredicate `|| || || || ||
||` BALL::NumberOfBoron `|| || || || ||
||` BALL::NumberOfBromine `|| || || || ||
||` BALL::NumberOfCarbon `|| || || || ||
||` BALL::NumberOfChlorine `|| || || || ||
||` BALL::NumberOfDoubleBonds `|| || || || ||
||` BALL::NumberOfFlourine `|| || || || ||
||` BALL::NumberOfHeavyAtoms `|| || || || ||
||` BALL::NumberOfHeavyBonds `|| || || || ||
||` BALL::NumberOfHydrogen `|| || || || ||
||` BALL::NumberOfHydrogenBondAcceptors `|| || || || ||
||` BALL::NumberOfHydrogenBondDonors `|| || || || ||
||` BALL::NumberOfHydrophobicAtoms `|| || || || ||
||` BALL::NumberOfIodine `|| || || || ||
||` BALL::NumberOfNitrogen `|| || || || ||
||` BALL::NumberOfOxygen `|| || || || ||
||` BALL::NumberOfPhosphorus `|| || || || ||
||` BALL::NumberOfRotatableBonds `|| || || || ||
||` BALL::NumberOfRotatableSingleBonds `|| || || || ||
||` BALL::NumberOfSingleBonds `|| || || || ||
||` BALL::NumberOfSulfur `|| || || || ||
||` BALL::NumberOfTripleBonds `|| || || || ||
||` BALL::NumericalIntegrator< Function, DataType > `|| || || || ||
||` BALL::NumericalSAS `|| || || || ||
||` BALL::NumericalSAS::Default `|| || || || ||
||` BALL::NumericalSAS::Option `|| || || || ||
||` BALL::Object `|| || || || ||
||` BALL::ObjectCreator `|| || || || ||
||` BALL::Options `|| || || || ||
||` BALL::Pair6_12InteractionEnergyProcessor `|| || || || ||
||` BALL::Pair6_12InteractionEnergyProcessor::Default `|| || || || ||
||` BALL::Pair6_12InteractionEnergyProcessor::Option `|| || || || ||
||` BALL::Pair6_12RDFIntegrator `|| || || || ||
||` BALL::Pair6_12RDFIntegrator::Default `|| || || || ||
||` BALL::Pair6_12RDFIntegrator::Option `|| || || || ||
||` BALL::PairExpInteractionEnergyProcessor `|| || || || ||
||` BALL::PairExpInteractionEnergyProcessor::Default `|| || || || ||
||` BALL::PairExpInteractionEnergyProcessor::Option `|| || || || ||
||` BALL::PairExpRDFIntegrator `|| || || || ||
||` BALL::PairExpRDFIntegrator::Default `|| || || || ||
||` BALL::PairExpRDFIntegrator::Option `|| || || || ||
||` BALL::ParameterDescription `|| || || || ||
||` BALL::Parameters `|| || || || ||
||` BALL::ParameterSection `|| || || || ||
||` BALL::ParamFile `|| || || || ||
||` BALL::ParsedFunction< arg > `|| || || || ||
||` BALL::PartialBondOrderAssignment `|| || || || ||
||` BALL::PartialChargeBase `|| || || || ||
||` BALL::PartialChargeProcessor `|| || || || ||
||` BALL::Path `|| || || || ||
||` BALL::PB `|| || || || ||
||` BALL::PBScoring `|| || || || ||
||` BALL::PCMCavFreeEnergyProcessor `|| || || || ||
||` BALL::PCMCavFreeEnergyProcessor::Default `|| || || || ||
||` BALL::PCMCavFreeEnergyProcessor::Option `|| || || || ||
||` BALL::PDB::AdditionalAtomInfo `|| || || || ||
||` BALL::PDB::BookKeeping `|| || || || ||
||` BALL::PDB::RecordANISOU `|| || || || ||
||` BALL::PDB::RecordATOM `|| || || || ||
||` BALL::PDB::RecordAUTHOR `|| || || || ||
||` BALL::PDB::RecordCAVEAT `|| || || || ||
||` BALL::PDB::RecordCISPEP `|| || || || ||
||` BALL::PDB::RecordCOMPND `|| || || || ||
||` BALL::PDB::RecordCON06 `|| || || || ||
||` BALL::PDB::RecordCON061 `|| || || || ||
||` BALL::PDB::RecordCON062 `|| || || || ||
||` BALL::PDB::RecordCON063 `|| || || || ||
||` BALL::PDB::RecordCON064 `|| || || || ||
||` BALL::PDB::RecordCONECT `|| || || || ||
||` BALL::PDB::RecordCRYST1 `|| || || || ||
||` BALL::PDB::RecordCRYST1::UnitCell `|| || || || ||
||` BALL::PDB::RecordDBREF `|| || || || ||
||` BALL::PDB::RecordDBREF::EndingDatabaseSegment `|| || || || ||
||` BALL::PDB::RecordDBREF::EndingSequence `|| || || || ||
||` BALL::PDB::RecordDBREF::InitialDatabaseSegment `|| || || || ||
||` BALL::PDB::RecordDBREF::InitialSequence `|| || || || ||
||` BALL::PDB::RecordEND `|| || || || ||
||` BALL::PDB::RecordENDMDL `|| || || || ||
||` BALL::PDB::RecordEXPDTA `|| || || || ||
||` BALL::PDB::RecordFORMUL `|| || || || ||
||` BALL::PDB::RecordFTNOTE `|| || || || ||
||` BALL::PDB::RecordHEADER `|| || || || ||
||` BALL::PDB::RecordHELIX `|| || || || ||
||` BALL::PDB::RecordHET `|| || || || ||
||` BALL::PDB::RecordHETATM `|| || || || ||
||` BALL::PDB::RecordHETNAM `|| || || || ||
||` BALL::PDB::RecordHETSYN `|| || || || ||
||` BALL::PDB::RecordHYDBND `|| || || || ||
||` BALL::PDB::RecordHYDBND::HydrogenAtom `|| || || || ||
||` BALL::PDB::RecordHYDBND::HydrogenPartnerAtom `|| || || || ||
||` BALL::PDB::RecordJRNL `|| || || || ||
||` BALL::PDB::RecordKEYWDS `|| || || || ||
||` BALL::PDB::RecordLINK `|| || || || ||
||` BALL::PDB::RecordLINK::LinkPartner `|| || || || ||
||` BALL::PDB::RecordMASTER `|| || || || ||
||` BALL::PDB::RecordMODEL `|| || || || ||
||` BALL::PDB::RecordMODRES `|| || || || ||
||` BALL::PDB::RecordMTRIX1 `|| || || || ||
||` BALL::PDB::RecordMTRIX2 `|| || || || ||
||` BALL::PDB::RecordMTRIX3 `|| || || || ||
||` BALL::PDB::RecordOBSLTE `|| || || || ||
||` BALL::PDB::RecordORIGX1 `|| || || || ||
||` BALL::PDB::RecordORIGX2 `|| || || || ||
||` BALL::PDB::RecordORIGX3 `|| || || || ||
||` BALL::PDB::RecordREMARK `|| || || || ||
||` BALL::PDB::RecordREVDAT `|| || || || ||
||` BALL::PDB::RecordSCALE1 `|| || || || ||
||` BALL::PDB::RecordSCALE2 `|| || || || ||
||` BALL::PDB::RecordSCALE3 `|| || || || ||
||` BALL::PDB::RecordSEQADV `|| || || || ||
||` BALL::PDB::RecordSEQRES `|| || || || ||
||` BALL::PDB::RecordSHEET `|| || || || ||
||` BALL::PDB::RecordSIGATM `|| || || || ||
||` BALL::PDB::RecordSIGUIJ `|| || || || ||
||` BALL::PDB::RecordSITE `|| || || || ||
||` BALL::PDB::RecordSLTBRG `|| || || || ||
||` BALL::PDB::RecordSLTBRG::PartnerAtom `|| || || || ||
||` BALL::PDB::RecordSOURCE `|| || || || ||
||` BALL::PDB::RecordSPRSDE `|| || || || ||
||` BALL::PDB::RecordSSBOND `|| || || || ||
||` BALL::PDB::RecordTER `|| || || || ||
||` BALL::PDB::RecordTITLE `|| || || || ||
||` BALL::PDB::RecordTURN `|| || || || ||
||` BALL::PDB::RecordTVECT `|| || || || ||
||` BALL::PDB::RecordTypeFormat `|| || || || ||
||` BALL::PDB::RecordUNKNOWN `|| || || || ||
||` BALL::PDB::Residue `|| || || || ||
||` BALL::PDB::Structure `|| || || || ||
||` BALL::PDB::Structure::AtomEntry `|| || || || ||
||` BALL::PDB::Structure::ConectAtomList `|| || || || ||
||` BALL::PDB::Structure::NCSMatrix `|| || || || ||
||` BALL::PDB::Structure::UnitCellInfo `|| || || || ||
||` BALL::PDBAtom `|| || || || ||
||` BALL::PDBAtomIteratorTraits `|| || || || ||
||` BALL::PDBFile `|| || || || ||
||` BALL::PDBFile::Default `|| || || || ||
||` BALL::PDBFile::Option `|| || || || ||
||` BALL::PDBInfo `|| || || || ||
||` BALL::PDBRecords `|| || || || ||
||` BALL::Peak< PositionType > `|| || || || ||
||` BALL::PeakList< PT > `|| || || || ||
||` BALL::PeptideCapProcessor `|| || || || ||
||` BALL::Peptides::AminoAcidDescriptor `|| || || || ||
||` BALL::Peptides::NameConverter `|| || || || ||
||` BALL::Peptides::NameConverter::Default `|| || || || ||
||` BALL::Peptides::NameConverter::Option `|| || || || ||
||` BALL::Peptides::PeptideBuilder `|| || || || ||
||` BALL::PeriodicBoundary `|| || || || ||
||` BALL::PeriodicBoundary::Default `|| || || || ||
||` BALL::PeriodicBoundary::Option `|| || || || ||
||` BALL::PersistenceManager `|| || || || ||
||` BALL::PersistentObject `|| || || || ||
||` BALL::PharmacophoreConstraint `|| || || || ||
||` BALL::PiecewiseFunction `|| || || || ||
||` BALL::PiecewisePolynomial `|| || || || ||
||` BALL::PierottiCavFreeEnergyProcessor `|| || || || ||
||` BALL::PierottiCavFreeEnergyProcessor::Default `|| || || || ||
||` BALL::PierottiCavFreeEnergyProcessor::Option `|| || || || ||
||` BALL::PLP `|| || || || ||
||` BALL::PLP::GhTorsion `|| || || || ||
||` BALL::PLP::NonBondedPairData `|| || || || ||
||` BALL::PLPScoring `|| || || || ||
||` BALL::PluginHandler `|| || || || ||
||` BALL::PluginManager `|| || || || ||
||` BALL::Polarity `|| || || || ||
||` BALL::PolarSolvation `|| || || || ||
||` BALL::PolarSolvation::Default `|| || || || ||
||` BALL::PolarSolvation::Option `|| || || || ||
||` BALL::PolarVdWSurface `|| || || || ||
||` BALL::PositivePolarVdWSurface `|| || || || ||
||` BALL::PositiveVdWSurface `|| || || || ||
||` BALL::Potential1210 `|| || || || ||
||` BALL::Potential1210::Data `|| || || || ||
||` BALL::Potential1210::Values `|| || || || ||
||` BALL::PreciseTime `|| || || || ||
||` BALL::PreferencesObject `|| || || || ||
||` BALL::PrincipalMomentOfInertia `|| || || || ||
||` BALL::PrincipalMomentOfInertiaX `|| || || || ||
||` BALL::PrincipalMomentOfInertiaY `|| || || || ||
||` BALL::PrincipalMomentOfInertiaZ `|| || || || ||
||` BALL::Processor `|| || || || ||
||` BALL::Product< First, Second, DataType > `|| || || || ||
||` BALL::PropertyManager `|| || || || ||
||` BALL::Protein `|| || || || ||
||` BALL::ProteinIteratorTraits `|| || || || ||
||` BALL::ProteinPredicate `|| || || || ||
||` BALL::PTE_ `|| || || || ||
||` BALL::PTE_::SymbolToElement `|| || || || ||
||` BALL::PubChemDownloader `|| || || || ||
||` BALL::PyColorRGBAVector `|| || || || ||
||` BALL::PyCompositeList `|| || || || ||
||` BALL::PyDatasetVector `|| || || || ||
||` BALL::PyIndexList `|| || || || ||
||` BALL::PyInterpreter `|| || || || ||
||` BALL::QSAR::ALLModel `|| || || || ||
||` BALL::QSAR::AutomaticModelCreator `|| || || || ||
||` BALL::QSAR::BayesModel `|| || || || ||
||` BALL::QSAR::ClassificationModel `|| || || || ||
||` BALL::QSAR::ClassificationValidation `|| || || || ||
||` BALL::QSAR::ConfigIO `|| || || || ||
||` BALL::QSAR::Exception::ConfigurationReadingError `|| || || || ||
||` BALL::QSAR::Exception::FeatureSelectionParameterError `|| || || || ||
||` BALL::QSAR::Exception::InconsistentUsage `|| || || || ||
||` BALL::QSAR::Exception::InvalidActivityID `|| || || || ||
||` BALL::QSAR::Exception::KernelParameterError `|| || || || ||
||` BALL::QSAR::Exception::ModelParameterError `|| || || || ||
||` BALL::QSAR::Exception::NoPCAVariance `|| || || || ||
||` BALL::QSAR::Exception::PropertyError `|| || || || ||
||` BALL::QSAR::Exception::SingularMatrixError `|| || || || ||
||` BALL::QSAR::Exception::TooManyPLSComponents `|| || || || ||
||` BALL::QSAR::Exception::WrongDataType `|| || || || ||
||` BALL::QSAR::Exception::WrongFileFormat `|| || || || ||
||` BALL::QSAR::FeatureSelection `|| || || || ||
||` BALL::QSAR::FeatureSelectionConfiguration `|| || || || ||
||` BALL::QSAR::GPModel `|| || || || ||
||` BALL::QSAR::InputConfiguration `|| || || || ||
||` BALL::QSAR::InputPartitioningConfiguration `|| || || || ||
||` BALL::QSAR::Kernel `|| || || || ||
||` BALL::QSAR::KernelModel `|| || || || ||
||` BALL::QSAR::KNNModel `|| || || || ||
||` BALL::QSAR::KPCRModel `|| || || || ||
||` BALL::QSAR::KPLSModel `|| || || || ||
||` BALL::QSAR::LatentVariableModel `|| || || || ||
||` BALL::QSAR::LDAModel `|| || || || ||
||` BALL::QSAR::LibsvmModel `|| || || || ||
||` BALL::QSAR::LibsvmModel::svm_model `|| || || || ||
||` BALL::QSAR::LinearModel `|| || || || ||
||` BALL::QSAR::LogitModel `|| || || || ||
||` BALL::QSAR::MLRModel `|| || || || ||
||` BALL::QSAR::Model `|| || || || ||
||` BALL::QSAR::ModelConfiguration `|| || || || ||
||` BALL::QSAR::ModelFactory< T > `|| || || || ||
||` BALL::QSAR::NBModel `|| || || || ||
||` BALL::QSAR::NonLinearModel `|| || || || ||
||` BALL::QSAR::OPLSModel `|| || || || ||
||` BALL::QSAR::PCRModel `|| || || || ||
||` BALL::QSAR::PLSModel `|| || || || ||
||` BALL::QSAR::PredictionConfiguration `|| || || || ||
||` BALL::QSAR::QSARData `|| || || || ||
||` BALL::QSAR::Registry `|| || || || ||
||` BALL::QSAR::RegistryEntry `|| || || || ||
||` BALL::QSAR::RegressionModel `|| || || || ||
||` BALL::QSAR::RegressionValidation `|| || || || ||
||` BALL::QSAR::RegressionValidation::BackupData `|| || || || ||
||` BALL::QSAR::RRModel `|| || || || ||
||` BALL::QSAR::SNBModel `|| || || || ||
||` BALL::QSAR::Statistics `|| || || || ||
||` BALL::QSAR::SVMModel `|| || || || ||
||` BALL::QSAR::SVRModel `|| || || || ||
||` BALL::QSAR::Validation `|| || || || ||
||` BALL::QSAR::ValidationConfiguration `|| || || || ||
||` BALL::QuadraticAngleBend `|| || || || ||
||` BALL::QuadraticAngleBend::Data `|| || || || ||
||` BALL::QuadraticAngleBend::Values `|| || || || ||
||` BALL::QuadraticBondStretch `|| || || || ||
||` BALL::QuadraticBondStretch::Data `|| || || || ||
||` BALL::QuadraticBondStretch::Values `|| || || || ||
||` BALL::QuadraticImproperTorsion `|| || || || ||
||` BALL::QuadraticImproperTorsion::Data `|| || || || ||
||` BALL::QuadraticImproperTorsion::Values `|| || || || ||
||` BALL::Quadruple< T1, T2, T3, T4 > `|| || || || ||
||` BALL::QuaternionGene `|| || || || ||
||` BALL::QuaternionParameter `|| || || || ||
||` BALL::RadialDistributionFunction `|| || || || ||
||` BALL::RadiusRuleProcessor `|| || || || ||
||` BALL::RandomAccessIterator< Container, DataType, Position, Traits > `|| || || || ||
||` BALL::RandomCoilShiftProcessor `|| || || || ||
||` BALL::RandomEvaluation `|| || || || ||
||` BALL::RandomNumberGenerator `|| || || || ||
||` BALL::RDFIntegrator `|| || || || ||
||` BALL::RDFParameter `|| || || || ||
||` BALL::RDFSection `|| || || || ||
||` BALL::Receptor `|| || || || ||
||` BALL::Reciprocal< Function, DataType > `|| || || || ||
||` BALL::ReconstructFragmentProcessor `|| || || || ||
||` BALL::ReducedSurface `|| || || || ||
||` BALL::ReferenceArea `|| || || || ||
||` BALL::RegularExpression `|| || || || ||
||` BALL::ReissCavFreeEnergyProcessor `|| || || || ||
||` BALL::ReissCavFreeEnergyProcessor::Default `|| || || || ||
||` BALL::ReissCavFreeEnergyProcessor::Option `|| || || || ||
||` BALL::RelHydrophobicVdWSurface `|| || || || ||
||` BALL::RelNegativePartialCharge `|| || || || ||
||` BALL::RelNegativePolarVdWSurface `|| || || || ||
||` BALL::RelNegativeVdWSurface `|| || || || ||
||` BALL::RelNumberOfRotatableBonds `|| || || || ||
||` BALL::RelNumberOfRotatableSingleBonds `|| || || || ||
||` BALL::RelPolarVdWSurface `|| || || || ||
||` BALL::RelPositivePartialCharge `|| || || || ||
||` BALL::RelPositivePolarVdWSurface `|| || || || ||
||` BALL::RelPositiveVdWSurface `|| || || || ||
||` BALL::Rescorer `|| || || || ||
||` BALL::Rescoring `|| || || || ||
||` BALL::Rescoring1D `|| || || || ||
||` BALL::Rescoring3D `|| || || || ||
||` BALL::Rescoring4D `|| || || || ||
||` BALL::Rescoring::RescoreQSARData `|| || || || ||
||` BALL::Residue `|| || || || ||
||` BALL::ResidueChecker `|| || || || ||
||` BALL::ResidueIDPredicate `|| || || || ||
||` BALL::ResidueIteratorTraits `|| || || || ||
||` BALL::ResiduePredicate `|| || || || ||
||` BALL::ResidueRotamerSet `|| || || || ||
||` BALL::ResidueRotamerSet::RotamerProbabilityGreaterThan_ `|| || || || ||
||` BALL::ResidueTorsions `|| || || || ||
||` BALL::ResidueTorsions::Data `|| || || || ||
||` BALL::ResourceEntry `|| || || || ||
||` BALL::ResourceEntry::IteratorTraits_ `|| || || || ||
||` BALL::ResourceFile `|| || || || ||
||` BALL::Result `|| || || || ||
||` BALL::Result::ResultData `|| || || || ||
||` BALL::RGroupAssembler `|| || || || ||
||` BALL::RingAnalyser `|| || || || ||
||` BALL::RingAnalyser::Ring `|| || || || ||
||` BALL::RingFinder `|| || || || ||
||` BALL::RingPerceptionProcessor `|| || || || ||
||` BALL::RingPerceptionProcessor::Default `|| || || || ||
||` BALL::RingPerceptionProcessor::Option `|| || || || ||
||` BALL::RingPerceptionProcessor::PathMessage_ `|| || || || ||
||` BALL::RingPerceptionProcessor::TNode_ `|| || || || ||
||` BALL::RMSDMinimizer `|| || || || ||
||` BALL::RMSDMinimizer::IncompatibleCoordinateSets `|| || || || ||
||` BALL::RMSDMinimizer::TooFewCoordinates `|| || || || ||
||` BALL::RombergIntegrator< Function, DataType > `|| || || || ||
||` BALL::Rotamer `|| || || || ||
||` BALL::RotamerLibrary `|| || || || ||
||` BALL::RotateBond `|| || || || ||
||` BALL::RotateBonds `|| || || || ||
||` BALL::RotationalEntropy `|| || || || ||
||` BALL::RSComputer `|| || || || ||
||` BALL::RSComputer::ProbePosition `|| || || || ||
||` BALL::RSEdge `|| || || || ||
||` BALL::RSFace `|| || || || ||
||` BALL::RSVertex `|| || || || ||
||` BALL::RuleEvaluator `|| || || || ||
||` BALL::RuleProcessor `|| || || || ||
||` BALL::SASEdge `|| || || || ||
||` BALL::SASFace `|| || || || ||
||` BALL::SASTriangulator `|| || || || ||
||` BALL::SASVertex `|| || || || ||
||` BALL::ScoreGridSet `|| || || || ||
||` BALL::ScoringBaseFunction `|| || || || ||
||` BALL::ScoringComponent `|| || || || ||
||` BALL::ScoringFunction `|| || || || ||
||` BALL::ScoringFunction::Default `|| || || || ||
||` BALL::ScoringFunction::Option `|| || || || ||
||` BALL::ScoringFunction::Result `|| || || || ||
||` BALL::ScoringOptimizer `|| || || || ||
||` BALL::ScoringOptimizer::Complex `|| || || || ||
||` BALL::ScoringOptimizer::Result `|| || || || ||
||` BALL::SCWRLRotamerFile `|| || || || ||
||` BALL::SDFile `|| || || || ||
||` BALL::SDGenerator `|| || || || ||
||` BALL::SDGenerator::AtomComparator `|| || || || ||
||` BALL::SDGenerator::Default `|| || || || ||
||` BALL::SDGenerator::Option `|| || || || ||
||` BALL::SecondaryStructure `|| || || || ||
||` BALL::SecondaryStructureIteratorTraits `|| || || || ||
||` BALL::SecondaryStructurePredicate `|| || || || ||
||` BALL::SecondaryStructureProcessor `|| || || || ||
||` BALL::Selectable `|| || || || ||
||` BALL::SelectedPredicate `|| || || || ||
||` BALL::Selector `|| || || || ||
||` BALL::SESComputer `|| || || || ||
||` BALL::SESEdge `|| || || || ||
||` BALL::SESFace `|| || || || ||
||` BALL::SESSingularityCleaner `|| || || || ||
||` BALL::SESSingularityCleaner::ProbeIntersection `|| || || || ||
||` BALL::SESTriangulator `|| || || || ||
||` BALL::SESVertex `|| || || || ||
||` BALL::ShiftedLVMMMinimizer `|| || || || ||
||` BALL::ShiftedLVMMMinimizer::Default `|| || || || ||
||` BALL::ShiftedLVMMMinimizer::Option `|| || || || ||
||` BALL::ShiftModel `|| || || || ||
||` BALL::ShiftModel1D `|| || || || ||
||` BALL::ShiftModel2D `|| || || || ||
||` BALL::ShiftModule `|| || || || ||
||` BALL::SideChainOptimizer `|| || || || ||
||` BALL::SideChainPlacementProcessor `|| || || || ||
||` BALL::SideChainPlacementProcessor::Default `|| || || || ||
||` BALL::SideChainPlacementProcessor::Method `|| || || || ||
||` BALL::SideChainPlacementProcessor::Option `|| || || || ||
||` BALL::SimpleBase `|| || || || ||
||` BALL::SimpleDownloader `|| || || || ||
||` BALL::SimpleDownloaderHelper::BasicHelper `|| || || || ||
||` BALL::SimpleDownloaderHelper::DLArrayHelper `|| || || || ||
||` BALL::SimpleDownloaderHelper::DLHelper `|| || || || ||
||` BALL::SimpleDownloaderHelper::DLThread `|| || || || ||
||` BALL::SimpleDownloaderHelper::HelperThread `|| || || || ||
||` BALL::SimpleDownloaderHelper::QFtpHackHelper `|| || || || ||
||` BALL::SimpleDownloaderHelper::QFtpHackThread `|| || || || ||
||` BALL::SimpleDownloaderHelper::UPThread `|| || || || ||
||` BALL::SimpleExperiment1D `|| || || || ||
||` BALL::SingleBondsPredicate `|| || || || ||
||` BALL::SizeOfSSSR `|| || || || ||
||` BALL::SLICKEnergy `|| || || || ||
||` BALL::SLICKEnergy::Default `|| || || || ||
||` BALL::SLICKEnergy::Option `|| || || || ||
||` BALL::SLICKScore `|| || || || ||
||` BALL::SLICKScore::Default `|| || || || ||
||` BALL::SLICKScore::Option `|| || || || ||
||` BALL::SmartsMatcher `|| || || || ||
||` BALL::SmartsMatcher::RecStruct_ `|| || || || ||
||` BALL::SmartsMatcher::RecStructCore_ `|| || || || ||
||` BALL::SmartsMatcher::RecStructPool_ `|| || || || ||
||` BALL::SmartsParser `|| || || || ||
||` BALL::SmartsParser::SPAtom `|| || || || ||
||` BALL::SmartsParser::SPAtom::Property `|| || || || ||
||` BALL::SmartsParser::SPAtom::PropertyValue `|| || || || ||
||` BALL::SmartsParser::SPBond `|| || || || ||
||` BALL::SmartsParser::SPEdge `|| || || || ||
||` BALL::SmartsParser::SPNode `|| || || || ||
||` BALL::SmartsParser::State `|| || || || ||
||` BALL::SMARTSPredicate `|| || || || ||
||` BALL::SmilesParser `|| || || || ||
||` BALL::SmilesParser::SPAtom `|| || || || ||
||` BALL::SmilesParser::SPBond `|| || || || ||
||` BALL::SmilesParser::State `|| || || || ||
||` BALL::SnapShot `|| || || || ||
||` BALL::SnapShotManager `|| || || || ||
||` BALL::SnapShotManager::Default `|| || || || ||
||` BALL::SnapShotManager::Option `|| || || || ||
||` BALL::Solvation `|| || || || ||
||` BALL::SolventAccessibleSurface `|| || || || ||
||` BALL::SolventAtomDescriptor `|| || || || ||
||` BALL::SolventDescriptor `|| || || || ||
||` BALL::SolventExcludedSurface `|| || || || ||
||` BALL::SolventParameter `|| || || || ||
||` BALL::SolventPredicate `|| || || || ||
||` BALL::SortedPosition2 `|| || || || ||
||` BALL::SortedPosition3 `|| || || || ||
||` BALL::Sp2HybridizedPredicate `|| || || || ||
||` BALL::Sp3HybridizedPredicate `|| || || || ||
||` BALL::Spectrum< DataT, PeakT, PositionT > `|| || || || ||
||` BALL::SpHybridizedPredicate `|| || || || ||
||` BALL::SquareFunction< Function, DataType > `|| || || || ||
||` BALL::StaticLigandFragment `|| || || || ||
||` BALL::StaticLigandFragment::Connection `|| || || || ||
||` BALL::SteepestDescentMinimizer `|| || || || ||
||` BALL::StrangLBFGSMinimizer `|| || || || ||
||` BALL::StrangLBFGSMinimizer::Default `|| || || || ||
||` BALL::StrangLBFGSMinimizer::Option `|| || || || ||
||` BALL::StretchComponent `|| || || || ||
||` BALL::String `|| || || || ||
||` BALL::StringHashMap< Value > `|| || || || ||
||` BALL::StructureMapper `|| || || || ||
||` BALL::StructurePreparer `|| || || || ||
||` BALL::Substring `|| || || || ||
||` BALL::Substring::InvalidSubstring `|| || || || ||
||` BALL::Substring::UnboundSubstring `|| || || || ||
||` BALL::Subtraction< First, Second, DataType > `|| || || || ||
||` BALL::SurfaceBase `|| || || || ||
||` BALL::SurfaceProcessor `|| || || || ||
||` BALL::System `|| || || || ||
||` BALL::TAngle< T > `|| || || || ||
||` BALL::TBox3< T > `|| || || || ||
||` BALL::TCircle3< T > `|| || || || ||
||` BALL::TContour< T > `|| || || || ||
||` BALL::TContourLine< T > `|| || || || ||
||` BALL::TContourSurface< T > `|| || || || ||
||` BALL::TContourSurface< T >::Cube `|| || || || ||
||` BALL::TCPIOStream `|| || || || ||
||` BALL::TCPServer `|| || || || ||
||` BALL::TCPServerThread `|| || || || ||
||` BALL::Templates `|| || || || ||
||` BALL::TextPersistenceManager `|| || || || ||
||` BALL::TFFT1D< ComplexTraits > `|| || || || ||
||` BALL::TFFT2D< ComplexTraits > `|| || || || ||
||` BALL::TFFT3D< ComplexTraits > `|| || || || ||
||` BALL::Timer `|| || || || ||
||` BALL::TimeStamp `|| || || || ||
||` BALL::TLine3< T > `|| || || || ||
||` BALL::TMatrix4x4< T > `|| || || || ||
||` BALL::TMutex< MutexType > `|| || || || ||
||` BALL::TMutex< QMutex > `|| || || || ||
||` BALL::TMutexLocker< MutexLockerType, MutexType > `|| || || || ||
||` BALL::TotalNegativePartialCharge `|| || || || ||
||` BALL::TotalPositivePartialCharge `|| || || || ||
||` BALL::TPlane3< T > `|| || || || ||
||` BALL::TQuaternion< T > `|| || || || ||
||` BALL::TrajectoryFile `|| || || || ||
||` BALL::TransformationManager `|| || || || ||
||` BALL::TransformationProcessor `|| || || || ||
||` BALL::TranslationProcessor `|| || || || ||
||` BALL::TReadLocker< ReadLockerType, ReadWriteLockType > `|| || || || ||
||` BALL::TReadWriteLock< ReadWriteLockType > `|| || || || ||
||` BALL::TReadWriteLock< QReadWriteLock > `|| || || || ||
||` BALL::TreeWidth< UndirectedGraph > `|| || || || ||
||` BALL::TreeWidth< UndirectedGraph >::BagContentWriter `|| || || || ||
||` BALL::TreeWidth< UndirectedGraph >::ComponentFilter_< ComponentMap > `|| || || || ||
||` BALL::TreeWidthImplementation< UndirectedGraph > `|| || || || ||
||` BALL::TreeWidthImplementation< UndirectedGraph >::FillInHeuristic `|| || || || ||
||` BALL::TreeWidthImplementation< UndirectedGraph >::GeneralLowerBoundAlgorithm< Criterion, Reducer > `|| || || || ||
||` BALL::TreeWidthImplementation< UndirectedGraph >::GreedyX< Criterion > `|| || || || ||
||` BALL::TreeWidthImplementation< UndirectedGraph >::MinorMinWidthCriterion `|| || || || ||
||` BALL::TreeWidthImplementation< UndirectedGraph >::MinorMinWidthReducer `|| || || || ||
||` BALL::TreeWidthImplementation< UndirectedGraph >::QuickBB< Lowerbound, Upperbound > `|| || || || ||
||` BALL::TreeWidthImplementation< UndirectedGraph >::QuickBB< Lowerbound, Upperbound >::QuickBBState `|| || || || ||
||` BALL::TreeWidthImplementation< UndirectedGraph >::TreeDecompositionBuilder< OriginalGraphType > `|| || || || ||
||` BALL::TRegularData1D< ValueType > `|| || || || ||
||` BALL::TRegularData1D< ValueType >::BlockValueType `|| || || || ||
||` BALL::TRegularData2D< ValueType > `|| || || || ||
||` BALL::TRegularData2D< ValueType >::BlockValueType `|| || || || ||
||` BALL::TRegularData2D< ValueType >::IndexType `|| || || || ||
||` BALL::TRegularData3D< ValueType > `|| || || || ||
||` BALL::TRegularData3D< ValueType >::BlockValueType `|| || || || ||
||` BALL::TRegularData3D< ValueType >::IndexType `|| || || || ||
||` BALL::Triangle `|| || || || ||
||` BALL::TriangleEdge `|| || || || ||
||` BALL::TrianglePoint `|| || || || ||
||` BALL::TriangulatedSAS `|| || || || ||
||` BALL::TriangulatedSES `|| || || || ||
||` BALL::TriangulatedSphere `|| || || || ||
||` BALL::TriangulatedSphere::Face `|| || || || ||
||` BALL::TriangulatedSurface `|| || || || ||
||` BALL::Triple< T1, T2, T3 > `|| || || || ||
||` BALL::TripleBondsPredicate `|| || || || ||
||` BALL::TRRFile `|| || || || ||
||` BALL::TRRFile::TRRHeader `|| || || || ||
||` BALL::TruePredicate `|| || || || ||
||` BALL::TSimpleBox3< T > `|| || || || ||
||` BALL::TSimpleMolecularGraph< Node, Edge > `|| || || || ||
||` BALL::TSphere3< T > `|| || || || ||
||` BALL::TSurface< T > `|| || || || ||
||` BALL::TSurface< T >::Triangle `|| || || || ||
||` BALL::TVector2< T > `|| || || || ||
||` BALL::TVector3< T > `|| || || || ||
||` BALL::TVector4< T > `|| || || || ||
||` BALL::TWriteLocker< WriteLockerType, ReadWriteLockType > `|| || || || ||
||` BALL::TypenameRuleProcessor `|| || || || ||
||` BALL::TypeRuleProcessor `|| || || || ||
||` BALL::UCK `|| || || || ||
||` BALL::UhligCavFreeEnergyProcessor `|| || || || ||
||` BALL::UhligCavFreeEnergyProcessor::Default `|| || || || ||
||` BALL::UhligCavFreeEnergyProcessor::Option `|| || || || ||
||` BALL::UnaryFunctor< ArgumentType, ResultType > `|| || || || ||
||` BALL::UnaryPredicate< T > `|| || || || ||
||` BALL::UnaryProcessor< T > `|| || || || ||
||` BALL::VanDerWaals `|| || || || ||
||` BALL::VanDerWaalsSlick `|| || || || ||
||` BALL::VanDerWaalsSlick::Default `|| || || || ||
||` BALL::VanDerWaalsSlick::Option `|| || || || ||
||` BALL::VdWSurface `|| || || || ||
||` BALL::VdWVolume `|| || || || ||
||` BALL::VertexAdjacency `|| || || || ||
||` BALL::VertexAdjacencyEquality `|| || || || ||
||` BALL::VIEW::AddBackboneModel `|| || || || ||
||` BALL::VIEW::AddBackboneModel::ModelPart `|| || || || ||
||` BALL::VIEW::AddBallAndStickModel `|| || || || ||
||` BALL::VIEW::AddCartoonModel `|| || || || ||
||` BALL::VIEW::AddLineModel `|| || || || ||
||` BALL::VIEW::AddSurfaceModel `|| || || || ||
||` BALL::VIEW::AddVanDerWaalsModel `|| || || || ||
||` BALL::VIEW::AmberConfigurationDialog `|| || || || ||
||` BALL::VIEW::AnimationThread `|| || || || ||
||` BALL::VIEW::AssignBondOrderConfigurationDialog `|| || || || ||
||` BALL::VIEW::AssignBondOrderResultsDialog `|| || || || ||
||` BALL::VIEW::AtomBondModelBaseProcessor `|| || || || ||
||` BALL::VIEW::AtomChargeColorProcessor `|| || || || ||
||` BALL::VIEW::AtomDistanceColorProcessor `|| || || || ||
||` BALL::VIEW::AtomOverview `|| || || || ||
||` BALL::VIEW::AtomOverview::ApplyProcessor `|| || || || ||
||` BALL::VIEW::AtomOverview::OverviewProcessor `|| || || || ||
||` BALL::VIEW::BALLThread `|| || || || ||
||` BALL::VIEW::BondProperties `|| || || || ||
||` BALL::VIEW::BoolEditorWidget `|| || || || ||
||` BALL::VIEW::Box `|| || || || ||
||` BALL::VIEW::BufferedRenderer `|| || || || ||
||` BALL::VIEW::ButtonEvent `|| || || || ||
||` BALL::VIEW::CalculateFDPBThread `|| || || || ||
||` BALL::VIEW::Camera `|| || || || ||
||` BALL::VIEW::CanvasWidget `|| || || || ||
||` BALL::VIEW::CanvasWidget::PixmapItem `|| || || || ||
||` BALL::VIEW::ChainColorProcessor `|| || || || ||
||` BALL::VIEW::ChannelFormat `|| || || || ||
||` BALL::VIEW::CharmmConfigurationDialog `|| || || || ||
||` BALL::VIEW::ClippingDialog `|| || || || ||
||` BALL::VIEW::ClippingPlane `|| || || || ||
||` BALL::VIEW::ColorButton `|| || || || ||
||` BALL::VIEW::ColorByGridProcessor `|| || || || ||
||` BALL::VIEW::ColorExtension2 `|| || || || ||
||` BALL::VIEW::ColorHSV `|| || || || ||
||` BALL::VIEW::ColoringSettingsDialog `|| || || || ||
||` BALL::VIEW::ColorMap `|| || || || ||
||` BALL::VIEW::ColorProcessor `|| || || || ||
||` BALL::VIEW::ColorRGBA `|| || || || ||
||` BALL::VIEW::ColorTable `|| || || || ||
||` BALL::VIEW::ColorUnit `|| || || || ||
||` BALL::VIEW::ColorUnit::NotInHexFormat `|| || || || ||
||` BALL::VIEW::ColorUnitHue `|| || || || ||
||` BALL::VIEW::ComboBoxDelegate `|| || || || ||
||` BALL::VIEW::CompositeManager `|| || || || ||
||` BALL::VIEW::CompositeMessage `|| || || || ||
||` BALL::VIEW::CompositeProperties `|| || || || ||
||` BALL::VIEW::ConnectionObject `|| || || || ||
||` BALL::VIEW::ContourSurfaceDialog `|| || || || ||
||` BALL::VIEW::ControlSelectionMessage `|| || || || ||
||` BALL::VIEW::CreateRepresentationMessage `|| || || || ||
||` BALL::VIEW::CudaVolumeRenderer `|| || || || ||
||` BALL::VIEW::CustomColorProcessor `|| || || || ||
||` BALL::VIEW::Dataset `|| || || || ||
||` BALL::VIEW::DatasetControl `|| || || || ||
||` BALL::VIEW::DatasetController `|| || || || ||
||` BALL::VIEW::DatasetMessage `|| || || || ||
||` BALL::VIEW::DemoTutorialDialog `|| || || || ||
||` BALL::VIEW::DeselectControlsMessage `|| || || || ||
||` BALL::VIEW::DeviceEvent `|| || || || ||
||` BALL::VIEW::Disc `|| || || || ||
||` BALL::VIEW::DisplayProperties `|| || || || ||
||` BALL::VIEW::DockableRegularData1DWidget `|| || || || ||
||` BALL::VIEW::DockableRegularData2DWidget `|| || || || ||
||` BALL::VIEW::DockDialog `|| || || || ||
||` BALL::VIEW::DockingController `|| || || || ||
||` BALL::VIEW::DockingFinishedMessage `|| || || || ||
||` BALL::VIEW::DockingThread `|| || || || ||
||` BALL::VIEW::DockProgressDialog `|| || || || ||
||` BALL::VIEW::DockResultController `|| || || || ||
||` BALL::VIEW::DockResultDialog `|| || || || ||
||` BALL::VIEW::DockResultDialog::Compare_ `|| || || || ||
||` BALL::VIEW::DockWidget `|| || || || ||
||` BALL::VIEW::DoubleEditorWidget `|| || || || ||
||` BALL::VIEW::DownloadElectronDensity `|| || || || ||
||` BALL::VIEW::DownloadPDBFile `|| || || || ||
||` BALL::VIEW::DragLogView `|| || || || ||
||` BALL::VIEW::EditFunctions `|| || || || ||
||` BALL::VIEW::EditMode `|| || || || ||
||` BALL::VIEW::EditOperation `|| || || || ||
||` BALL::VIEW::EditOperationDialog `|| || || || ||
||` BALL::VIEW::EditSettings `|| || || || ||
||` BALL::VIEW::EditSingleShortcut `|| || || || ||
||` BALL::VIEW::ElementColorProcessor `|| || || || ||
||` BALL::VIEW::EnergyMinimizerThread `|| || || || ||
||` BALL::VIEW::ExportGeometryDialog `|| || || || ||
||` BALL::VIEW::FakeDriver `|| || || || ||
||` BALL::VIEW::FDPBDialog `|| || || || ||
||` BALL::VIEW::FieldLineCreator `|| || || || ||
||` BALL::VIEW::FieldLinesDialog `|| || || || ||
||` BALL::VIEW::FileObserver `|| || || || ||
||` BALL::VIEW::FinishedSimulationMessage `|| || || || ||
||` BALL::VIEW::FloatEditorWidget `|| || || || ||
||` BALL::VIEW::ForceColorProcessor `|| || || || ||
||` BALL::VIEW::ForceModel `|| || || || ||
||` BALL::VIEW::FrameBuffer `|| || || || ||
||` BALL::VIEW::FrameBufferFormat `|| || || || ||
||` BALL::VIEW::GenericControl `|| || || || ||
||` BALL::VIEW::GenericSelectionMessage `|| || || || ||
||` BALL::VIEW::GeometricControl `|| || || || ||
||` BALL::VIEW::GeometricFitDialog `|| || || || ||
||` BALL::VIEW::GeometricObject `|| || || || ||
||` BALL::VIEW::GeometricObjectSelectionMessage `|| || || || ||
||` BALL::VIEW::GLDisplayList `|| || || || ||
||` BALL::VIEW::GLDisplayList::DisplayListRedeclaration `|| || || || ||
||` BALL::VIEW::GLDisplayList::NestedDisplayList `|| || || || ||
||` BALL::VIEW::GLDisplayList::NoDisplayListAvailable `|| || || || ||
||` BALL::VIEW::GLOffscreenTarget `|| || || || ||
||` BALL::VIEW::GLRenderer `|| || || || ||
||` BALL::VIEW::GLRenderer::WrongModes `|| || || || ||
||` BALL::VIEW::GLRenderWindow `|| || || || ||
||` BALL::VIEW::GridColorWidget `|| || || || ||
||` BALL::VIEW::GridVisualisation `|| || || || ||
||` BALL::VIEW::GridVisualizationDialog `|| || || || ||
||` BALL::VIEW::HBondModelProcessor `|| || || || ||
||` BALL::VIEW::HeadTrackingEvent `|| || || || ||
||` BALL::VIEW::HelpViewer `|| || || || ||
||` BALL::VIEW::Hotkey `|| || || || ||
||` BALL::VIEW::HotkeyTable `|| || || || ||
||` BALL::VIEW::HTMLBasedInterface `|| || || || ||
||` BALL::VIEW::HTMLInterfaceAction `|| || || || ||
||` BALL::VIEW::HTMLView `|| || || || ||
||` BALL::VIEW::HTMLViewDock `|| || || || ||
||` BALL::VIEW::IconLoader `|| || || || ||
||` BALL::VIEW::InputDeviceDriver `|| || || || ||
||` BALL::VIEW::InputDevPluginHandler `|| || || || ||
||` BALL::VIEW::InputPlugin `|| || || || ||
||` BALL::VIEW::IntEditorWidget `|| || || || ||
||` BALL::VIEW::InteractionMode `|| || || || ||
||` BALL::VIEW::InteractionModeManager `|| || || || ||
||` BALL::VIEW::InterpolateColorProcessor `|| || || || ||
||` BALL::VIEW::Label `|| || || || ||
||` BALL::VIEW::LabelDialog `|| || || || ||
||` BALL::VIEW::LabelModel `|| || || || ||
||` BALL::VIEW::LightSettings `|| || || || ||
||` BALL::VIEW::LightSource `|| || || || ||
||` BALL::VIEW::Line `|| || || || ||
||` BALL::VIEW::LogEvent `|| || || || ||
||` BALL::VIEW::LogView `|| || || || ||
||` BALL::VIEW::MainControl `|| || || || ||
||` BALL::VIEW::MainControlPreferences `|| || || || ||
||` BALL::VIEW::MaterialSettings `|| || || || ||
||` BALL::VIEW::MDSimulationThread `|| || || || ||
||` BALL::VIEW::Mesh `|| || || || ||
||` BALL::VIEW::MeshBuffer `|| || || || ||
||` BALL::VIEW::Message `|| || || || ||
||` BALL::VIEW::MessageEvent `|| || || || ||
||` BALL::VIEW::MinimizationDialog `|| || || || ||
||` BALL::VIEW::MMFF94ConfigurationDialog `|| || || || ||
||` BALL::VIEW::ModelInformation `|| || || || ||
||` BALL::VIEW::ModelProcessor `|| || || || ||
||` BALL::VIEW::ModelSettingsDialog `|| || || || ||
||` BALL::VIEW::ModifyRepresentationDialog `|| || || || ||
||` BALL::VIEW::ModularWidget `|| || || || ||
||` BALL::VIEW::MolecularControl `|| || || || ||
||` BALL::VIEW::MolecularControl::MyTreeWidgetItem `|| || || || ||
||` BALL::VIEW::MolecularDynamicsDialog `|| || || || ||
||` BALL::VIEW::MolecularFileDialog `|| || || || ||
||` BALL::VIEW::MolecularStructure `|| || || || ||
||` BALL::VIEW::MolecularTaskMessage `|| || || || ||
||` BALL::VIEW::MoleculeColorProcessor `|| || || || ||
||` BALL::VIEW::MotionTrackingEvent `|| || || || ||
||` BALL::VIEW::MoveMode `|| || || || ||
||` BALL::VIEW::MultiColorExtension `|| || || || ||
||` BALL::VIEW::MultiLine `|| || || || ||
||` BALL::VIEW::MyTextBrowser `|| || || || ||
||` BALL::VIEW::NetworkPreferences `|| || || || ||
||` BALL::VIEW::NewSelectionMessage `|| || || || ||
||` BALL::VIEW::NotificationEvent `|| || || || ||
||` BALL::VIEW::OccupancyColorProcessor `|| || || || ||
||` BALL::VIEW::OpenBruker1DFile `|| || || || ||
||` BALL::VIEW::OpenBruker2DFile `|| || || || ||
||` BALL::VIEW::OpenSavePreferences `|| || || || ||
||` BALL::VIEW::ParsedFunctionDialog `|| || || || ||
||` BALL::VIEW::PDBInfoEditorWidget `|| || || || ||
||` BALL::VIEW::PDBInfoEditorWidget::EditorPDBInfoDialog `|| || || || ||
||` BALL::VIEW::PeptideDialog `|| || || || ||
||` BALL::VIEW::PickingMode `|| || || || ||
||` BALL::VIEW::PixelFormat `|| || || || ||
||` BALL::VIEW::PluginDialog `|| || || || ||
||` BALL::VIEW::PluginModel `|| || || || ||
||` BALL::VIEW::Point `|| || || || ||
||` BALL::VIEW::PositionColorProcessor `|| || || || ||
||` BALL::VIEW::POVRenderer `|| || || || ||
||` BALL::VIEW::POVRenderer::POVRendererClippingPlane `|| || || || ||
||` BALL::VIEW::Preferences `|| || || || ||
||` BALL::VIEW::PreferencesEntry `|| || || || ||
||` BALL::VIEW::PreferencesEntry::ExtendedPreferencesObject `|| || || || ||
||` BALL::VIEW::PropDeleteWidget `|| || || || ||
||` BALL::VIEW::PropEditorWidget `|| || || || ||
||` BALL::VIEW::PropertyEditor `|| || || || ||
||` BALL::VIEW::PTEDialog `|| || || || ||
||` BALL::VIEW::PubChemDialog `|| || || || ||
||` BALL::VIEW::PubChemDialog::ParsedResult_ `|| || || || ||
||` BALL::VIEW::PubChemDialogPrivate::DownloadHelper `|| || || || ||
||` BALL::VIEW::PythonHighlighter `|| || || || ||
||` BALL::VIEW::PythonSettings `|| || || || ||
||` BALL::VIEW::PythonValidator `|| || || || ||
||` BALL::VIEW::PyWidget `|| || || || ||
||` BALL::VIEW::PyWidget::MyLineEdit `|| || || || ||
||` BALL::VIEW::PyWidget::MyTextEdit `|| || || || ||
||` BALL::VIEW::QuadMesh `|| || || || ||
||` BALL::VIEW::QuadMesh::Quadruple `|| || || || ||
||` BALL::VIEW::RaytraceableContourSurfaceDialog `|| || || || ||
||` BALL::VIEW::RaytraceableGrid `|| || || || ||
||` BALL::VIEW::RaytraceableGridController `|| || || || ||
||` BALL::VIEW::RaytracingRenderer `|| || || || ||
||` BALL::VIEW::RegisterHelpSystemMessage `|| || || || ||
||` BALL::VIEW::RegularData1DWidget `|| || || || ||
||` BALL::VIEW::RegularData2DWidget `|| || || || ||
||` BALL::VIEW::RegularData3DController `|| || || || ||
||` BALL::VIEW::Renderer `|| || || || ||
||` BALL::VIEW::RenderSetup `|| || || || ||
||` BALL::VIEW::RenderTarget `|| || || || ||
||` BALL::VIEW::RenderToBufferFinishedEvent `|| || || || ||
||` BALL::VIEW::Representation `|| || || || ||
||` BALL::VIEW::RepresentationManager `|| || || || ||
||` BALL::VIEW::RepresentationMessage `|| || || || ||
||` BALL::VIEW::ResidueNameColorProcessor `|| || || || ||
||` BALL::VIEW::ResidueNumberColorProcessor `|| || || || ||
||` BALL::VIEW::ResidueTypeColorProcessor `|| || || || ||
||` BALL::VIEW::Resolution `|| || || || ||
||` BALL::VIEW::RotateMode `|| || || || ||
||` BALL::VIEW::RTfactRenderer `|| || || || ||
||` BALL::VIEW::RTfactRenderer::RTfactData `|| || || || ||
||` BALL::VIEW::RunGAMESSDialog `|| || || || ||
||` BALL::VIEW::RunPythonThread `|| || || || ||
||` BALL::VIEW::Scene `|| || || || ||
||` BALL::VIEW::SceneMessage `|| || || || ||
||` BALL::VIEW::SDWidget `|| || || || ||
||` BALL::VIEW::SDWidget::Default `|| || || || ||
||` BALL::VIEW::SDWidget::Option `|| || || || ||
||` BALL::VIEW::SecondaryStructureColorProcessor `|| || || || ||
||` BALL::VIEW::ServerPreferences `|| || || || ||
||` BALL::VIEW::ServerWidget `|| || || || ||
||` BALL::VIEW::ServerWidget::BALLViewServer `|| || || || ||
||` BALL::VIEW::ServerWidget::NotCompositeObject `|| || || || ||
||` BALL::VIEW::SetCamera `|| || || || ||
||` BALL::VIEW::SetClippingPlane `|| || || || ||
||` BALL::VIEW::ShortcutDialog `|| || || || ||
||` BALL::VIEW::ShortcutRegistry `|| || || || ||
||` BALL::VIEW::ShortcutTableModel `|| || || || ||
||` BALL::VIEW::ShortcutTableView `|| || || || ||
||` BALL::VIEW::ShowDisplayPropertiesMessage `|| || || || ||
||` BALL::VIEW::ShowHelpMessage `|| || || || ||
||` BALL::VIEW::SimpleBox `|| || || || ||
||` BALL::VIEW::SimulationThread `|| || || || ||
||` BALL::VIEW::SnapshotManagerInterface `|| || || || ||
||` BALL::VIEW::SnapshotVisualisationDialog `|| || || || ||
||` BALL::VIEW::Sphere `|| || || || ||
||` BALL::VIEW::Stage `|| || || || ||
||` BALL::VIEW::Stage::RaytracingMaterial `|| || || || ||
||` BALL::VIEW::StageSettings `|| || || || ||
||` BALL::VIEW::StereoSettingsDialog `|| || || || ||
||` BALL::VIEW::STLRenderer `|| || || || ||
||` BALL::VIEW::StringEditorWidget `|| || || || ||
||` BALL::VIEW::SyncClippingPlanesMessage `|| || || || ||
||` BALL::VIEW::TemperatureFactorColorProcessor `|| || || || ||
||` BALL::VIEW::TestFramework `|| || || || ||
||` BALL::VIEW::TestFramework::MyEventThread `|| || || || ||
||` BALL::VIEW::TestFramework::MyMouseEvent `|| || || || ||
||` BALL::VIEW::TextEditorWidget `|| || || || ||
||` BALL::VIEW::TextEditorWidget::LineNumbers `|| || || || ||
||` BALL::VIEW::TilingRenderer `|| || || || ||
||` BALL::VIEW::TrajectoryController `|| || || || ||
||` BALL::VIEW::TransformationEvent6D `|| || || || ||
||` BALL::VIEW::TransformationMessage `|| || || || ||
||` BALL::VIEW::TreeWidget `|| || || || ||
||` BALL::VIEW::TRenderWindow< taPixelDatatype > `|| || || || ||
||` BALL::VIEW::Tube `|| || || || ||
||` BALL::VIEW::TwoColoredLine `|| || || || ||
||` BALL::VIEW::TwoColoredTube `|| || || || ||
||` BALL::VIEW::UIntEditorWidget `|| || || || ||
||` BALL::VIEW::UIOperationMode `|| || || || ||
||` BALL::VIEW::UndoManagerDialog `|| || || || ||
||` BALL::VIEW::UpdateRepresentationThread `|| || || || ||
||` BALL::VIEW::VectorGridController `|| || || || ||
||` BALL::VIEW::Vertex `|| || || || ||
||` BALL::VIEW::Vertex2 `|| || || || ||
||` BALL::VIEW::VIEWPlugin `|| || || || ||
||` BALL::VIEW::VRMLRenderer `|| || || || ||
||` BALL::VIEW::XML3DRenderer `|| || || || ||
||` BALL::VIEW::XML3DRenderer::XML3DRendererClippingPlane `|| || || || ||
||` BALL::Visitor< Host > `|| || || || ||
||` BALL::XDRPersistenceManager `|| || || || ||
||` BALL::XYZFile `|| || || || ||
||` BALL::ZagrebIndex `|| || || || ||