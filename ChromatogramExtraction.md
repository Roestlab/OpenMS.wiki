# **Chromatogram Extraction**

#### 1. Mapping Transitions to SWATHs
For a typical workflow in which transitions are only expected to be found in one SWATH, mapping is performed with [selectSwathTransitions()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathHelper.html#a9832edcb7af2ad8b0604c698f89955c9). 
<br></br>
In PRM and PASEF, transitions may be found in more than one SWATH so alternative selection of SWATHs is performed directly in the [performExtraction](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathWorkflow.html#ab05292f25706cd33df5095543bcaa613) function
1. **PASEF `-pasef`**: Expect SWATHs that may overlap across m/z and IM. If a transition is found in more than one SWATH, select the SWATH in which the transition is most centered across IM.
1. **PRM `matching_window_only`**: Expect SWATHs that may overlap across m/z. If transition found in multiple SWATHs select the SWATH in which the transition is most centered across m/z

#### 2. Preparing the Batches 
Compounds/peptides in the library are split up into batches using [selectCompoundsForBatch()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathWorkflow.html#a7af813bd8f10e3f77f1dcd3467a4e136)). The maximum number of compounds in a batch is specified by `batchSize`. Each batch is a [LightTargetedExperiment](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/structOpenSwath_1_1LightTargetedExperiment.html) containing only compounds/peptides in the batch.

#### 3. Perform Extraction
Extraction is performed batchwise using the [MS1Extraction_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathWorkflowBase.html#aebbc52db0e8a2ae2863db3cd938a80da) method for MS1 and directly in the [performExtraction()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathWorkflow.html#ab05292f25706cd33df5095543bcaa613) method for MS2 however both call the same helper functions and will thus be discussed simultaneoulsy. Helper functions for preparing coordinates are found in the [ChromatogramExtractor](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1ChromatogramExtractor.html#details) class and functions for extraction are found in the [ChromatogramExtractorAlgorithm](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1ChromatogramExtractorAlgorithm.html#details) class.

1. For each transition/precursor, compute the coordinates of extraction ([prepareExtractionCoordinates_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathWorkflowBase.html#a8f4c737f5f5ec60518a96938e9b43592), [prepare_coordinates()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1ChromatogramExtractor.html#a314cef777d91ccc7821d91f71143db99) - signature with LightTargetedExperiment)
    1. Coordinates consist of:
        1. rt_start = precursor_rt - (`rt_extraction_window`) / 2
        2. rt_end = precursor_rt + (`rt_extraction_window`) / 2
        1. Id
        1. m/z
        1. Ion Mobility (optional)
2. Extract Chromatograms ([extractChromatograms()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1ChromatogramExtractorAlgorithm.html#aa0926953eebb295ce10a8ed3041d6921))
    1. Ensure that the coordinates are sorted by m/z
    1. For each spectrum:
        1. Fetch the m/z and intensity arrays and IM array (if present)
        1. For each transition coordinate:
            1. If the spectrum RT is in range of the transition coordinate RT, perfom extraction (no IM - [extract_value_tophat()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1ChromatogramExtractorAlgorithm.html#a28f4208ba6cbda53011d502d69ed24ad), with IM - [extract_value_tophat()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1ChromatogramExtractorAlgorithm.html#a971013af29ece5cb6f048bdb53a50ae6))
                1. Compute the m/z range (bounds set in OpenSwath parameters using ppm/Th cutoff)
                2. Add all of the intensities within m/z range (and IM range if set)

#### 4. Write Out Chromatogram                                        
1. Convert Chromatogram Ptr to [MSChromatogram](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MSChromatogram.html) and add metainformation ([return_chromatogram()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1ChromatogramExtractor.html#ae315cd1a6d341252d5bed68c6d880663))
1. Write out chromatogram