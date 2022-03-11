This page is intended to document how OpenSwath works on a technical level

# Executable

OpenSwathWorkflow is an executable that is most commonly used to run OpenSwath: https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/UTILS_OpenSwathWorkflow.html

It performs

- iRT / drift time alignment using [OpenSwathCalibrationWorkflow](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathCalibrationWorkflow.html) and the [SwathMapMassCorrection algorithm](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SwathMapMassCorrection.html)
- peak group extraction and scoring using [OpenSwathWorkflow](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathWorkflow.html), see below

# Data Structures

## Raw data
- [SwathMap](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/structOpenSwath_1_1SwathMap.html) 
Data structure to hold one SWATH map with information about upper / lower isolation window and whether the map is MS1 or MS2.
- [IMSDataConsumer](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Interfaces_1_1IMSDataConsumer.html): Data structure to store output chromatograms to (will be written on the fly). Can be mzML, sqMass (SQLite) or cached MS data.
- [MRMTransitionGroup](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroup.html#details): Group of transitions in a target proteomics experiment. Stores the transitions and their corresponding chromatogram. 

## Assay Library
- [TargetedExperiment](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1TargetedExperiment.html): An abstraction of a TraML file to hold proteins, peptides and transitions, relatively heavy in memory. Used to store an assay library.
- [LightTargetedExperiment](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/structOpenSwath_1_1LightTargetedExperiment.html) A light-weight version of TargetedExperiment used throughout OpenSwath (it uses less memory than TargetedExperiment).

## Processed Data
- [Feature](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/release/2.6.0/html/classOpenMS_1_1Feature.html#details): A 2D singal from a single analyte. Properties contained here include m/z, intensity, RT. Contains convex hull representing the feature.  Intensity is proportional to total ion count. 
- [MRMFeature](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMFeature.html#details): Container for storing a peak group. Made up of a features (fragment features and precursor feature) and scores for the peak group.

## Scores
Scores are stored in [OpenSwath__Scores](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/structOpenMS_1_1OpenSwath__Scores.html) 

# OpenSwathCalibrationWorkflow Algorithm

This uses a set of designated peptides (formerly called "iRT peptides") to calibrate the library data against the current DIA run with drift time, RT and m/z. The idea is to establish a mapping between the library values of these coordinates and the recorded values in the current run and compute a transformation function to map between the two. While [OpenSwathCalibrationWorkflow](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathCalibrationWorkflow.html) prepares the data and performs a crude peak picking of the most likely peak position, the calibration is done with the [SwathMapMassCorrection algorithm](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SwathMapMassCorrection.html).
 
# OpenSwathWorkflow Algorithm

The actual work of scoring is performed using the [OpenSwathWorkflow Algorithm](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathWorkflow.html) *after* the library is calibrated to the DIA run. 

The overall execution flow in this class is as follows (see performExtraction() function)

- Obtain precursor ion chromatograms (if enabled) through MS1Extraction_()
- Perform scoring of precursor ion chromatograms if no MS2 is given
- Iterate through each SWATH-MS window:
  - Select which transitions to extract (proceed in batches) using OpenSwathHelper::selectSwathTransitions()
  - Iterate through each batch of transitions:
    - Extract current batch of transitions from current SWATH window:
      - Select transitions for current batch (see selectCompoundsForBatch_())
      - Prepare transition extraction (see prepareExtractionCoordinates_())
      - Extract transitions using ChromatogramExtractor::extractChromatograms()
      - Convert data to OpenMS format using ChromatogramExtractor::return_chromatogram()
    - Score extracted transitions (see [scoreAllChromatograms_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathWorkflow.html#ad48238feb57bde92d9884ba148bb18c4))
    - Write scored chromatograms and peak groups to disk (see writeOutFeaturesAndChroms_())


## Transition selection
done in OpenSwathHelper::selectSwathTransitions() but with special functions for PASEF and PRM
## Chromatogram extraction 
See [ChromatogramExtractor](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1ChromatogramExtractor.html), uses a set of coordinates to extract either MS1 or MS2 chromatograms around a m/z coordinate within a window. For ion mobility, also considers an ion mobility window, the chromatograms are therefore for an ion mobility slice.
## Peak group identification
Peak picking (peak group border selection and quantification) is done with [MRMTransitionGroupPicker](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html)
### Peak boundary detection 
Segmentation happens by first doing peak picking on individual chromatograms (smoothing + peak picking) and then integrating these peaks across all chromatograms. This is done in [createMRMFeature()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#ab75e2224efb77809a761cae2a3b5c011)
### Quantification
The [PeakIntegrator](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakIntegrator.html) performs quantification, background subtraction etc. after peak boundaries are found
## Peak group scoring
After peak boundary detection, a peak is scored with [scorePeakgroups()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMFeatureFinderScoring.html#aaec8671f2bd6828b3deceb16e57fc441) which uses
- [OpenSwathScoring](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathScoring.html)
  - Scoring
  - [MRMScoring](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html)
  - [DIAScoring](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html) for DIA / SWATH type of scoring
  - [SONARScoring](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SONARScoring.html)
  - [IonMobilityScoring](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1IonMobilityScoring.html)

# Contribute

Please contribute to the documentation effort on this page and on [this branch](https://github.com/Roestlab/OpenMS/tree/feature/openswath_docu).