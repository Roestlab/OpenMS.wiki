## Introduction
Feature finding is performed by the [pickTransitionGroup()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#acce2a9f0fe8d27893f6a027a4598e8ba) method (invoked by [scoreAllChromatograms_](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathWorkflow.html#ad48238feb57bde92d9884ba148bb18c4)) which is found in the [MRMTransitionGroupPicker](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#details) module.


## 1. Pick Peaks in Each Chromatogram
Peak picking is performed by the [pickChromatogram](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerMRM.html#a4b927f91c584b38a1b49c62385faa804) function which takes a chromatogram as input and returns a smoothed version of the chromatogram as well as any peaks (defined by an apex and left and right bounds). found in the chromatogram. computes all peaks. This function is found in the [PeakPickerMRM](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerMRM.html#details) module. Peak picking is only performed for transitions labelled as `detecting`.


### A. Estimate S/N ratio for each datapoint using the median 
The `S/N ratio` represents the ratio between the target intensity and the background noise. In this case, S/N is computed for each point by using the point's intensity as its signal and dividing this by the estimated noise, which is computed using a median histogram apporach. 
If the `signal_to_noise` parameter is set > 0, then a [SignalToNoiseEstimatorMedian\<MSChromatogram\>](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SignalToNoiseEstimatorMedian.html#details) S/N will be computed using the [computeSTN_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SignalToNoiseEstimatorMedian.html#ab59b399c80a3702b5e9ab344f1b0c013) which computes S/N using a sliding window approach.  
1. Compute the `max_intensity`. Any intensities above the `max_intensity` will be added to the last histogram bin. This depends on the mode set.
    1. `AUTOMAXBYSTDEV` (default) 
        1. Guassian Estimator on raw data
        1. `max_intensity` = `mean` + `sqrt(variance` + `auto_max_stdev_Factor_`
    2. `AUTOMAXBYPERCENT` = `max_intensity` is the intensity at a certain percentile
    3. `MANUAL` = `max_intensity` is set manually
1. For each datapoint in the chromatogram 
    1. Collect a range of data points around it (dependent on `win_len`). 
    1. Noise = median of the intensities in the current window OR `noise_for_empty_window` if there is not a sufficient number of points in the window `< min_required_elements`
    1. Divide target's intensity by the computed noise
    

### B. Smooth Chromatograms
Smoothing is done directly in the [pickChromatogram](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerMRM.html#a4b927f91c584b38a1b49c62385faa804). The default is to smooth using SGolay.
 1. [SGolay](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SavitzkyGolayFilter.html#details) (using [filter(chromatogram)](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SavitzkyGolayFilter.html#a47d169c7b206df3b6f5ffbcb4577f036) ) - enabled using `-PeakPickerMRM::use_gauss false`
 1. [Gaussian](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1GaussFilter.html#details) (using [filter(chromatogram)](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1GaussFilterAlgorithm.html#adae57856832c2737c37eee4f7de94404)) - enabled by setting `PeakPickerMRM::use_gauss True`
 1. Crawdad - enabled by setting `-PeakPickerMRM::method` to `crawdad`
     - If smoothing is done with crawdad, *all* peak picking is done with the [pickChromatogramCrawdad_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerMRM.html#a929c9b63f674974a1a0ba7e2927c1bd4) function
 

### C. Find peak seeds (apex) in the chromatogram ([pick_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerMRM.html#a929c9b63f674974a1a0ba7e2927c1bd4))
Peak picking seeds is done using the [pick_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerHiRes.html#ab9e5a3023f260a53408528784745bd54) method in [PeakPickerHiRes](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerHiRes.html#details). Although this method also computes the peak boundaries, this output is not used by OpenSwath since OpenSwath has its own peak boundary detection methods discussed below. Thus, we will not discuss peak boundary detection here. 
<br></br>
A peak maximum is defined a point which:
1. Has a greater intensity intensity than its left and right neighbour 
2. Oscillation is not occuring
    - Oscillation is defined as 
        1. Left peak neighbour is less than the point to its left 
        1. Right neighbour is less than the point on its right 
        1. These left-by-2 and right-by-2 points are greater than the s/n cutoff
3. Is above the S/N cutoff 
4. Left and right neighbours are above the S/N cutoff 

Notes
1. This function fethces RT values using the [getMZ()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Peak2D.html#a06ebcc52fface92b9bd2f676066ce3aa) method
2. S/N cutoff is specified by `PeakPickerMRM:signal_to_noise`


### D. Compute Peak Boundaries ([pickChromatogram_](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerMRM.html#a8b769921021505a535e2c7f3b95ea5b1))
1. It seems as though the peak boundaries from above are not saved just the peak maximum and the maximum intensities
1. However above only the retention time is recorded, so use [findClosestPeak](__) in order to find the index of the maximum retention time.  

2. Extend the peak to the left and the right 
    - Peak is extended as long as 
        - point to be appended is of lower intensity than the previous point OR the peak is smaller than the minimum peak width specified with `peak_width`
            - by default there is no minimum peak width 
            
1. Here record the index of the left_bound and the index of the right_bound
            

### E. Remove Overlapping Peaks  
Overlaps are removed by the [removeOverlappingPeaks_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerMRM.html#a32e45aa68f2b3679fc13d890879fc5a1) function (invoked by [pickChromatogram_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerMRM.html#a8b769921021505a535e2c7f3b95ea5b1)). Overlaps are only removed if `PeakPickerMRM::remove_overlapping_peaks` is `true`.

Overlapping peaks are defined as the current peak left bounds is greater than the next peak's right bounds. If peaks are overlapping, adjust the borders so that they are not overlapping anymore. 

### F. Integrate Peaks
For each peak boundaries, sum the signals across intensity this is done in the [integratePeaks_](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerMRM.html#a860273e681e047abb09bf4c433b93cd0) method (invoked by [pickChromatogram_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerMRM.html#a8b769921021505a535e2c7f3b95ea5b1)).


### G. Save Peaks
For each peak in the chromatogram save the peak left boundary, peak right boundary and the integrated intensity.


## 2. Determine the "Top" Peak
In order to prepare for the creation of an [MRMFeature](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMFeatureOpenMS.html#details) first the top peak in the transition group is determined. 
The top peak can be determined in 2 ways, specified by the `-TransitionGroupPicker::boundary_selection_method` argument. The default is `largest`. The functions below are invoked by [pickTransitionGroup()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#acce2a9f0fe8d27893f6a027a4598e8ba).

1. `largest` - Use the (transition, peak) combination with the highest intensity as the referecne peak [findLargestPeak()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#a045146dcd92bf478439b03c2f8d2a906) 
2. `widest` - Use the (transition, peak) combination with the widest chromatogram as the reference peak ([findWidestPeakIndices](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#ab05c2ea82ae05de82c0053abbd64f36f))


## 3. Create MRM Feature ([createMRMFeature()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#ab75e2224efb77809a761cae2a3b5c011))
This is done using the [createMRMFeature()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#ab75e2224efb77809a761cae2a3b5c011) method which takes in the transition_group, chromatograms and the (transition,peak) index of the "best" peak and returns an [MRMFeature](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMFeatureOpenMS.html#details). 

Features will continue to be created as long as:
1. Peaks remain 
2. Did not exceed the maximum number of reported features (specified by `TransitionGroupPicker::stop_after_feature`) 
3. Intensity / total XIC is grater than threshold (specified by `TransitionGroupPicker::??`)
    - do not really get this because intensity and total xic are then same?

### A. Determining the transition group boundaries ([recalculatePeakBorders_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#a64c84285913dee03464ad801e53f4001)) 
Peak boundaries are recomputed using the [recalculatePeakBorders_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#a64c84285913dee03464ad801e53f4001) function. This only occurs if `-TransitionGroupPicker::use_consensus` and `TransitionGroupPicker::recalculate_peaks` are set to `true`.

The function proceeds as follows:
1. For each chromatogram iterate through all peaks and find the peak with the maximum intensity with its apex in range of "best left" and "best right"
    1. This will result in 0 or 1 peak being chosen per transition 
1. If no peaks were found (i do not know why this would be because should be able to find the original peak that defined the best left and right) return the empty list
1. Compute the standard deviation of the right/left borders. 
1. If the standard deviation is acceptable (less than `TransitionGroupPicker::recalculate_peaks_max_z`) set the right/left boundary to the "pseudo median" 

If the peak apex fell out of range during correction, set the apex at the center of the left and right  

### B. Remove Overlapping features 
If `TransitionGroupPicker::use_consensus` is `true` remove overlapping features using [remove_overlapping_features()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#a5ce5987c655ea5a3bba8d24d7833d323). This method remvoes features which are between the left and right boundaries and determines the left and right boundaries. 
<br>
If `TransitionGroupPicker::use_consensus` is `false` determine the left and right boundaries using 
[pickApex()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#a4acbb9ac7b07052db5152499e487c63e). This method looks at each chromatogram, and chooses the chose the peak whose apex is closest to the consensus apex. If no peak is found in the chromatogram, use the consensus boundaries. 

### C. Compute Quality 
If `TransitionGroupPicker::compute_peak_quality` is `true`, compute the peak quality using [computeQuality](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#ac0c1751fb1ec417a811908518684cedb). If quality computing is enabled and below the `TransitionGroupPicker::minimal_quality` threshold, an empty feature is returned.

### D. Linear Resampling
This step performs actually computes the feature, ensuring all chromatograms are on the same common grid. 
Linear resampling of transition chromatograms is done using the [pickFragmentChromatograms()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#ae1ecfe54a35f8d3ab3394d68a760a08c) method and linear resampling of precursor chromatograms is done using [pickPrecursorChromatograms()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#ae3c48babfe33fc4a2c4051003b74e780). Both methods follow a similar workflow so a generalized workflow is discussed below. Before invoking the main methods [prepareMasterContainer_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#a3ac9cdcfcbd15d9752516eb895bcd366) is called to initiate a specturm container that will store the features. 

[pickFragmentChromatograms()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#ae1ecfe54a35f8d3ab3394d68a760a08c) iterates through all transitions in the peak group and performs the following:
1. If `TransitionGroupPicker::use_consensus` is `false` take the left and right edge of the transition
1. If the transition is labelled as `detecting` sum up all the intensities in the chromatogram
2. If `TransitionGroupPicker::compute_total_mi` is `true` take the sum of the mutual information for all detecting transitions (using [computeAndAppendRank()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath_1_1Scoring.html#afd2f1c1479717aa6794fe30fde36c32f) and [rankedMutualInformation()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath_1_1Scoring.html#a8949ac69388cdd11b4351d2714d9fb65) functions).
3. Resample the chromatogram (either the `smoothed` or `original` depending on the `TransitionGroupPicker::peak_integration` argument) (using [resampleChromatogram](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMTransitionGroupPicker.html#a875c59bae3e899e5d164e0f4b0321193))
    1. Determine the "start" and "end" RT of the chromatogram (with a little buffer room)
    2. Call [LinearResamplerAlign::raster()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakPickerMRM.html#a7aea7e2c269438ad0c62f0be190d00a9)
    3. Remove chromatograms without a single peak
    4. Compute the cross correlation scores for the collected intensities
    5. Determine the chromatogram with the minimum shape score and the maximum coelution score
    6. 
3. Integrate the Peak ([integratePeak()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakIntegrator.html#a0ed9c7148e7bb7e81e7d22df627ee41d))
    1. Integration method is determined by `PeakIntegrator::integration_type` which is by default the sum of intensities
4. Perform background subtraction 
    1. Background subtraction subtracts a set amount from the intensity
    1. `TransitionGroupPicker::background_subtraction` can be:
        1. `none` (default) - No background subtraction is performed
        2. `original`
             <br></br><img src="https://render.githubusercontent.com/render/math?math={\displaystyle\color{magenta}\frac{i_Li_R}{2}*N}">
            1. Where
                1. <code>i<sub>L</sub></code> is the intensity at left bounds
                2. <code>i<sub>R</sub></code> is the intensity of the right bounds
                3. `N` is the number of poins in the chromatogram
        3. `exact` - Use the [estimateBackground](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakIntegrator.html#ace8de0f5ddde706ae013557a8ceaa186) method
1. Save transition data in a [Feature](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1Feature.html#details)
    1. Quality = 0
    1. m/z - m/z of the precursor fragment
    2. RT - peak consensus 
    3. ConvexHull2D
        1. Hull points Intensity integrator calculation?
    4. total_mi (if `TransitionGroupPicker::compute_total_mi` is `true`)

Some peak group level data is computed as well including:
1. total_intensity - sum of intensities for all quantifying transitions
2. total_peak_apices - sum of apices for all quatifying transitions

*Note: for backwards compatibility 
peak shape metrics are computed ([calculatePeakShapeMetrics](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1PeakIntegrator.html#ab4e1107ad3f50e04a012e78c55c21979))*

### E. Write additional MRMFeature Metadata              
This metadata is written out at the end of the [createMRMTransition](__) function. Metadata saved here includes:

| MRMFeature Name | .osw Name | Description |
|--- | --- |--- |
|`PeptideRef` |  `???` | Transition group id associated with this MRMTransition |
|`leftWidth` | `FEATURE.??` | Left boundary of the peak group |
|`rightWidth` | `FEATURE.??` | Right boundary of the peak group |
|`total_xic` | `FEATURE.??` | sum of the integrated intensity for all transitions |
|`total_mi` |  `FEATURE.??` | Total MI score of the feature |
|`peak_apices_sum` | `FEATURE.??` | sum of all quantifying transition peak apices |
    
## 4. Check for overlapping peaks
This is done directly in the [pickTransitionGroup()] method. For each feature ensure that there are no "completly duplicate" transitions. If there are, discard them.