# Calibration

## Introduction
OpenSwath calibrates the RT, m/z and IM values using a set of designated peptides (formerly called "iRT peptides"). The idea is to establish a mapping between the library values of these coordinates and the recorded values in the current run and compute a transformation function to map between the two. 
Linear calibration is performed by the [performRTNormalization](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathCalibrationWorkflow.html#a7c5fa4af03dd8c3919b9972ddf9316ab) function (called by [performCalibration_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1TOPPOpenSwathBase.html#a9bcc5c67f25c721c51109d0a1914b145)). This function first calls [simpleExtractChromatograms_](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathCalibrationWorkflow.html#a74d9c07c1b100fd01e045f3e57212197) to extract the iRT chromatograms and then calls [doDataNormalization_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathCalibrationWorkflow.html#a8b377c862a6a7dfa6f68d1db357fb7eb) to perform RT, m/z and IM calibration.

## Chromatogram Extraction ([simpleExtractChromatograms_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathCalibrationWorkflow.html#a74d9c07c1b100fd01e045f3e57212197))
[simpleExtractChromatograms_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathCalibrationWorkflow.html#a74d9c07c1b100fd01e045f3e57212197)) extracts chromatogrmas for iRT calibration. It uses similar methods as in the normal chromatogram extraction. Note that there are alternative methods for SONAR which are not discussed here. For more information on extraction please see [Chromatogram Extraction](__) page.
1. Determine the SWATH which the transition is located in ([selectSwathTransitions](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathHelper.html#a9832edcb7af2ad8b0604c698f89955c9)).
    - **Note** This function is used for PASEF and PRM as well allowing for multiple windows to be associated with an iRT peptide? Later the best feature will be determined. 
1. For each transition/precursor, compute the coordinates of extraction ([prepareExtractionCoordinates_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathWorkflowBase.html#a8f4c737f5f5ec60518a96938e9b43592), [prepare_coordinates()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1ChromatogramExtractor.html#a314cef777d91ccc7821d91f71143db99))
2. Extract Chromatograms ([extractChromatograms()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1ChromatogramExtractorAlgorithm.html#aa0926953eebb295ce10a8ed3041d6921))
1. Convert Chromatogram Ptr to [MSChromatogram](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MSChromatogram.html) and add metainformation ([return_chromatogram()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1ChromatogramExtractor.html#ae315cd1a6d341252d5bed68c6d880663))
1. Check that chromatograms are not empty, if a chromatogram is empty, warn the user. 

After exiting the function the chromatogram can be written out if desired.

## Calibration
Calibration is performed across the RT, m/z and IM axis. First RT calibration is performed using the [MRMRTNormalizer](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMRTNormalizer.html#details) module based on methods described in [this](https://pubmed.ncbi.nlm.nih.gov/22577012/) publication.
RT calibration involves iteratively dropping outlier compounds untill a suitable regression (high R<sup>2</sup>) is computed. 

Then m/z and IM calibration is performed with the filtred set of iRT peptides using the [SwathMapMassCorrection](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SwathMapMassCorrection.html#details) module.

#### 1. Estimate the RT range of the iRT peptides ([estimateRTRange()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathHelper.html#ad9b79ac55579edcfe34a46f60575e386))
This is done by the [estimateRTRange()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathHelper.html#ad9b79ac55579edcfe34a46f60575e386) function by iterating through all peptides and storing the peptides with the maximum and minimum RT. 

#### 2. Store the peptide retention times in an intermediate map

#### 3. Feature finding on input chromatograms 
Here input chromatograms are picked to identify RT pairs from the input data using [MRMFeatureFinderScoring](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMFeatureFinderScoring.html#details). Since we do not want to assume any RT information when determining features, the following parameters are adjusted for feature detection:
- `Scores:use_rt_score` - false
- `Scores:use_elution_model_score` - false
- `stop_report_after_feature` - 1
- `TransitionGroupPicker:PeakPickerMRM:signal_to_noise` - 1.0
- `TransitionGroupPicker:compute_peak_quality` - false (if estimateBestPeptides is off)
- `TransitionGroupPicker:compute_peak_quality` - true (if estimateBestPeptides is on)
- `TransitionGroupPicker:minimal_quality` 
    
Feature finding is done in a similar manner to the main feature finder, see [here](Peak-Group-Identification) page for more details.
   
#### 4A. Find most likely correct feature for each compound [simpleFindBestFeature()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathHelper.html#a8b1e6dedcbcb10d76388dbd9ec98d7b1)
This method calls calls [getBestFeature()] to determine the feature with the highest score. A quality cutoff can be provided to ensure that the best feature returned is above a certain threshold. If a compound has no good features, will return no features.

#### 4B. Store pairs of RT mappings for best features
Store a vector of (exp_rt, theoretical_rt) tuples.

#### 5. Perform the outlier detection 
The function/algorithm used for detecting outliers depends on the`RTNormalization::outlierMethod` parameter. 

##### `none` - Skip this step

##### `iter_residual` or `iter_jackknife` - [removeOutliersIterative](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMRTNormalizer.html#a1f81e1967be462d7764891b9b979fd63) 
This method iteratively remove outliers until:
1. We have too few points (less points than `-min_coverage`)
2. The R<sup>2</sup> is higher than the upper limit (`-min_rsq`)
3. Cannot remove any more points (only occurs if `-useIterativeChauvenet` is `true`)
    - chauvnet's checks are computed using [chauvenet](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMRTNormalizer.html#a4cc07ce81c9018c772369e39d4c6010a)
    
To remove outliers:
1. Compute the linear regression 
1. Compute the R<sup>2</sup> of the linear regression
1. If R<sup>2</sup> < `-min_rsq` execute steps below, otherwise exit loop
    1. compute the residuals
    1. Determine the outlier to remove 1 point
        1. If `iter_jackknife` determine which datapoint removal results in the best R<sup>2</sup> [jackknifeOutlierCandidate_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMRTNormalizer.html#a91d7af35651dbb297e384597b8ee33ac)
        2. If `iter_residual` remove the datapoint with the largest residual [residualOutlierCandidate_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMRTNormalizer.html#a77d1ba3eb4a25a77e7c40e4ebca90147)
        1. If Chauvenet checking is turned off or Chauvenet conditions met remove the outlier. If not, exit the loops
    
If after removing all possible outliers the R<sup>2</sup> is below the cutoff we throw an exception.
If R<sup>2</sup> fit is good, we return a filtered vector of (exp_rt, theoretical_rt) tuples.

##### `ransac` - [removeOutliersRANSAC](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMRTNormalizer.html#a93fcf23c3bd7e325accced2345e5c6aa) 
- uses `-RTNormalization::RANSACMaxPercentRTThreshold`, `-RTNormalization::RANSACMaxIterations` and `-RTNormalization::RANSACSamplingSize`
**TODO**

#### 6. Check whether the found peptides fulfill the binned coverage criteria set by the user ([computeBinnedCoverage](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMRTNormalizer.html#adb5ad1e06e590333f8ce69bf48c50d6a))
[computeBinnedCoverage](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMRTNormalizer.html#adb5ad1e06e590333f8ce69bf48c50d6a) is only performed if `-RTNormalization::estimateBestPeptides` is `true`. 

`-RTNormalization::NrRTBins`
`-RTNormalization::MinPeptidesPerBin`
`-RTNormalization::MinBinsFilled`

This method proceeds as follows:
1. For each (exp_rt, theoretical_rt) tuple, determine what bin the compound is in
    1. Normalize the theoretical_rt to a value between 0 and 1 
    1. multiply by `-RTNormalization::NrRTBins`
    1. Truncate the value, (convert to integer, get rid of decimal), this is the bin number the peptide is in
1. For each bin check if it is filled (has more than `RTNormalization:MinPeptidesPerBin`
1. If #BinsFilled >= `-RTNormalization::MinBinsFilled` return True

#### 8A. Select the "correct" peaks for m/z correction (e.g. remove those not part of the linear regression) 
This involves removing the peaks that were considered "outliers" in the RT regression (not used in RT regression)

#### 8B. Perform m/z calibration [correctMZ()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SwathMapMassCorrection.html#af359b81bf1fef2e578a121e7253fbb00)(SwathMapMassCorrection)
This function computes a regression for m/z correction. The workflow for this function is as follows:
1. For each transition group
    1. fetch the peptide meta information 
    1. fetch the best feature associated with the transtion group ([findBestFeature](??)) 
        1. In this method, iterate through all features and find the one with the best overall quality [getOverallQuality()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Feature.html#a693e4a0aa8fe68fbebca577386d385f6) and fetch its retention time.
    1. Get the swath maps 
    1. Get the spectrum at this RT [fetchSpectrumSwath](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathScoring.html#a28feb359d9b1062a2f44f10529fc137a)
    1. For each transition
        1. Integrate the (adjusted) spectrum at the position of theoretical mass ([adjustExtractionWindow](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#a960d54428afdae17d7a2d1413ecf87eb)), ([integrateWindow](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#a225e2374eceb46b0d3ebcf84c344a23c))
        1. Store the data
            1. theoretical mz = what is stored in the library
            1. experimental mz is the intensity weighted mz of the transition.
            1. Weight = log2 of intensity
            1. Difference in m/z (ppm)
1. Compute the regression (based on `-mz_correction_function` parameter)
    1. `unweighted_regression` - compute unweighted regression [computeRegression](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Math_1_1LinearRegression.html#a4311a5a2a5df42f23a63522a811fd2eb)
    1. `weighted_regression`  - compute weighted linear regression [computeRegressionWeighted](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Math_1_1LinearRegression.html#a0d98e548c2be8760aea4e949388857b9)
    1. `quadratic_regression` - compute quadratic regression [computeRegression](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Math_1_1QuadraticRegression.html#a92f5b91c4d8bb7f473302f903abcf17c)
    1. `weighted_quadratic_regression` - compute weighted quadratic regression ([computeRegressionWeighted](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Math_1_1QuadraticRegression.html#a7b1cf1b3bdc1b2d3f2b8525c6026e380))
    1. `quadratic_regression_delta_ppm` - compute quadratic regression using ppm as weights ([computeRegressionWeighted](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Math_1_1QuadraticRegression.html#a7b1cf1b3bdc1b2d3f2b8525c6026e380))
    1. `regression_delta_ppm` - compute linear regression using ppm as weights ([computeRegressionWeighted](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Math_1_1LinearRegression.html#a0d98e548c2be8760aea4e949388857b9))
    1. `weighted_quadratic_regression_delta_ppm` - compute quadratic regression using ppm and intensity weights ([computeRegressionWeighted](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Math_1_1QuadraticRegression.html#a7b1cf1b3bdc1b2d3f2b8525c6026e380))
    
1. If in debug mode, compute the sum residual square before and after the regression
1. Replace the swath files with a transforming wrapper [SpectrumAcessQuadMZTransforming](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SpectrumAccessQuadMZTransforming.html#details)
    
#### 8C. Perform IM calibration [correctIM()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SwathMapMassCorrection.html#a981664a48864f26bcc410a0c7b3ce0d6)
This function computes a regression for IM correction. The type of regression performed is specified by the `???` parameter. Currently only linear regression is supported. is only performed if is controlled by the `Calibration:im_correction_function` parameter. This function is very similar to the [correctMZ()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMRTNormalizer.html#adb5ad1e06e590333f8ce69bf48c50d6a) function above. 

1. For each transition group 
    1. fetch the best feature associated with the transtion group ([findBestFeature](??)) 
        1. In this method, iterate through all features and find the one with the best overall quality [getOverallQuality()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Feature.html#a693e4a0aa8fe68fbebca577386d385f6) and fetch its retention time.
    1. Get the swath maps 
    1. Get the spectrum at this RT [fetchSpectrumSwath](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathScoring.html#a28feb359d9b1062a2f44f10529fc137a)
    1. For each transition (including MS1 level if enabled)
        1. Integrate the (adjusted) spectrum at the position of theoretical mass ([adjustExtractionWindow](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#a960d54428afdae17d7a2d1413ecf87eb)), ([integrateWindow](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#a225e2374eceb46b0d3ebcf84c344a23c))
        1. Store the data
            1. theoretical mz = what is stored in the library
            1. experimental mz is the intensity weighted mz of the transition.
            1. Weight = log2 of intensity
            1. Difference in m/z (ppm)

1. Compute the regression, currently only linear regression is supported ([computeRegression()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Math_1_1LinearRegression.html#a4311a5a2a5df42f23a63522a811fd2eb)

1. Fit the model ([fitModel](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1TransformationDescription.html#a7703888e680ea25672baf4e831987ed3))
    
#### 9. Store RT transformation, using the selected model ([fitModel](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1TransformationDescription.html#a7703888e680ea25672baf4e831987ed3))


## Non Linear Calibration
If there is a non-linear iRT file present, then non-linear calibration is performed *after* linear calibration. 
Non linear calibration uses the [simpleExtractChromatograms_](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathCalibrationWorkflow.html#a74d9c07c1b100fd01e045f3e57212197) and [doDataNormalization_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathCalibrationWorkflow.html#a8b377c862a6a7dfa6f68d1db357fb7eb) discussed above. For non linear extraction `estimateBestPpetides` is *always* true and the `-rt_extraction_window` is set at 600.