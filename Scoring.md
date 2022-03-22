# Scoring

## Introduction
- Scoring is performed by the [scoreAllChromatograms()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathWorkflow.html#ad48238feb57bde92d9884ba148bb18c4) which calls the [scorePeakgroups()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMFeatureFinderScoring.html#aaec8671f2bd6828b3deceb16e57fc441) method to score each peakgroup. 
- [scorePeakgroups()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMFeatureFinderScoring.html#aaec8671f2bd6828b3deceb16e57fc441) is a driver function which computes 7 main types of scores: 
    1. **Chromatographic Scoring:** [calculateChromatographicScores()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathScoring.html#a737d0e1e2d00dc362d3e253d2350da5f)
    2. **Library Scores:** [calculateLibraryScores()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathScoring.html#a0198086c48fda4673c212fb3809ad7b0)
    3. **Single Spectrum Scores:** [calculateDIAScores()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathScoring.html#a7abd13dfa92a771ecb071efed03668e9)
    4. **Sonar Scores:** [computeSonarScores](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SONARScoring.html#a8c9906189e9f2a62085ab1df699d8e86)
    1. **Unique Ion Signature Scores (UIS):** [scoreIdentification_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMFeatureFinderScoring.html#a09c3d81f9bc924dd0ae6135cee8d136a)
    1. **Intensity Score:** Computed in place
    5. **Elution Model Score:** [calcElutionFitScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1EmgScoring.html#ac5822ffcd9928f92293073d490c79f4b)
- To compute scores involving the MS1 spectrum, the `-enable_ms1` flag must be set.

## 1. Chromatographic Scoring
Chromatographic scores are calculated the driver function [calculateChromatographicScores()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathScoring.html#a737d0e1e2d00dc362d3e253d2350da5f) which calls functions in the [MRMScoring](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#details) module.

### Shape and Coelution Scores
- Shape scores are based on the cross correlation (sliding dot product) of the intensity arrays of transitions in a peak group.
- The OpenMS implementation of cross correlation is performed by [calculateCrossCorrelation()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath_1_1Scoring.html#a0f492ffdc1c1458843ac9c1f17e9f777) and can be summarized by the equation below.

<img src="https://render.githubusercontent.com/render/math?math={\displaystyle\color{magenta}Z[d]=\sum_{i=0}^{i=N-1}x_i y_{i%2Bd}}" width="200" height="100">

- `Z` is the correlation array, where the index of `Z` represents the delay
- `x` and `y` are intensity vectors
- `d` is the delay, this can be any value from `(-len(X), len(X))`
- `N` is the length of `x` and `y` 
- If <code>y<sub>i</sub></code> is out of the range of the array, then <code>y<sub>i</sub>=0</code>

To compute the Cross Correlation Matrix ([initializeXCorrMatrix()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a2c0b24f61553201eccc1eccbae6fd381))
1. For each transtion, normalize the intensity chromatogram ([standardize_data()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath_1_1Scoring.html#aa755534eb4feae3d28ef3f5c065f97fc)).
    - To normalize, for each value, subtract the mean and divide by the standard deviation
1. For each pair of transition level features, compute the cross correlation  ([normalizedCorssCorrelationPost()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath_1_1Scoring.html#ab52baff1f98453c4bb042d47be95b81f) which calls [calculateCrossCorrelation()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath_1_1Scoring.html#a0f492ffdc1c1458843ac9c1f17e9f777)).
    - Record the maximum cross correlation and the delay which resulted in the maximum cross correlation

#### Shape Scores (`-use_shape_score`):
2. `VAR_XCORR_SHAPE` = Mean of all entries in the cross correlation matrix ([calcXcorrShapeScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#aaebb8c2ee1463d0b8046feee3eef9b86)).
3. `VAR_XCORR_SHAPE_WEIGHTED` = Weighted mean (by library intensity) of all entries in the cross correlation matrix ([calcXcorrShapeWeightedScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a726693f7d985aaf8386eca784a72b5fe)).

<img src="https://render.githubusercontent.com/render/math?math={\displaystyle\color{magenta}\sum_{i=0}^{i=N}\sum_{j=0}^{j=M}X_{i,j} L_i L_j}" width="200" height="100">

- `X` is an `N x M` matrix of cross correlations for all transitions
- `L` is the array of library intensities 
    
#### Coelution Scores (`-use_coelution_score`)
1. `VAR_XCORR_COELUTION` = Mean of all delays in cross correlation matrix + standard deviation of all delays ([calcXcorrCoelutionScore](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a7318a059862436d75501b17a048361c9)).
2. `VAR_XCORR_COELUTION_WEIGHTED` = Weighted mean by intensity ([calcXcorrCoelutionWeightedScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a179f5eb502f8aa08995473a20ababd9f)).
    - similar to `VAR_XCORR_SHAPE_WEIGHTED` but instead of correlation values use the lag values.

### MS1 level Shape and Coelution Scores (`-use_ms1_correlation`)
These scores are present in the `FEATURE_MS1` table. There are 3 different types of scores.

#### 1. Precursor - Between MS1 Isotopes
The cross correlation matrix is computed between 
all MS1 isotopes ([initializeXCorrPrecursorMatrix()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#ae857428f0a079db6f027678721ca21b7)).

Scores include:
1. `VAR_XCORR_SHAPE` = Mean of all entries in cross correlation matrix ([calcXcorrPrecursorShapeScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a6e78b23c78ef5c4d2f6a3367c3343379)).
2. `VAR_XCORR_COELUTION` = Mean of all delays + standard deviation of all delays ([calcXcorrPrecursorCoelutionScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a922d228f67d44d5873a41286127af0cd)).

#### 2. Contrast - MS1 Isotopes Against Transitions 
Here, the cross correlation contrast matrix is computed such that each row represents an MS1 isotope and each column representing a transition ([initializeXCorrPrecursorContrastMatrix()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a8387bd61c9785ee16a332ea50db6a473)).

Scores include:
1. `VAR_XCORR_SHAPE_CONTRAST` = Mean of all entries in cross correlation matrix ([calcXcorrPrecursorContrastShapeScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a9edacb237a775bffe6a92a65b9750a68)).
1. `VAR_XCORR_COELUTION` = Mean of all delays + standard deviation of all delays ([calcXcorrPrecursorContrastCoelutionScore](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a9edacb237a775bffe6a92a65b9750a68)).
    
#### 3. Combined - All vs All 
In this matrix, MS1 isotopes and transitions make up both rows and columns ([initializeXCorrPrecursorCombinedMatrix()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a3e507ceec52dbc555710a1f96acd33a7)).

Scores include:
1. `VAR_XCORR_SHAPE_CONTRAST` = Mean of all entries in cross correlation matrix ([calcXcorrPrecursorCombinedShapeScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#ab1f4c2d2dfac7cc8af0e30e3282baf93)).
2. `VAR_XCORR_COELUTION` = Mean of all delays + standard deviation all delays ([calcXcorrPrecursorCombinedCoelutionScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a7d44c7281a21731a875cb4c80eca376d)).  

### Number of Peaks Score (`-use_nr_peaks_score`)
`NR_PEAKS` = Number of transition level features in the peak group

### Signal-To-Noise Score (`-use_sn_score`)
`VAR_LOG_SN_SCORE` = log(S/N Score)
   - SN score is the mean of all transition level signal-to-noise estimators across retention time ([calcSNScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#acd124754736912b00d86f5d6f45b75ce)).

### MS2 Mutual Information (MI) Scores (`-use_mi_score`)
These scores are based on taking the mutual information score between pairs of transition's chromatograms. To compute the mutual information between a pair of 1D arrays
1. For each array compute the rank array (this value of each element is the ordering of the array from least to greatest)
    1. E.g. the rank array `[10, 30, 20, 20]` would be `[0,3,1,1]`
2. Count the number of each rank in the array 
    1. E.g. continuing example above `{O:1, 1:2, 2:0, 3:1}`, each of these entries is a "state"
1. Take the mean of equation below for all states

<img src="https://render.githubusercontent.com/render/math?math={\displaystyle\color{magenta}log(\frac{\#JointStates\ \#SecondStates}{\#FirstStates})}}" width="200" height="100">

4. Add `log(length_array)` and divide by `log(2)`

Similar to shape scores first we compute a matrix with all pairs of transitions and then derrive the scores from that matrix. 

To compute the MI Matrix ([InitializeMIMatrix()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a97f65d26a2d1e3d4ede469d9c15f98a4)):

1. For each transition compute the rank vector (a vector with length of the number of transitions saving the position with the maximum intensity) ([computeRankVector()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath_1_1Scoring.html#a878f202f0835cda82dd81309ad7302c4)).
2. For each pair of transitions compute the MI score (see description above) ([rankedMutualInformation()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath_1_1Scoring.html#a8949ac69388cdd11b4351d2714d9fb65)]).

Scores computed from the matrix include:
1. `VAR_MI_SCORE`= Mean of all entries in MI matrix ([calcMIScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a21dd01d2c88ca9b0337683eb7758c93f)).
2. `VAR_MI_WEIGHTED_SCORE` = Weighted (based on library intensity) mean of all scores in MI matrix ([calcMIWeightedScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a50d5acabf58fc43592c16893fd08313c)).
3. `TOTAL_MI`
3. `VAR_MI_RATIO_SCORE` = `VAR_MI_SCORE` / `TOTAL_MI`
    - *Note: this score is computed in the [scorePeakgroups()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMFeatureFinderScoring.html#aaec8671f2bd6828b3deceb16e57fc441) function.*
    - Only enabled if `-use_total_mi_score` is set.


### MS1 Mutual Information Scores (`use_ms1_mi`)
Similar to coelution and shape scores there are 3 different types of MI MS1 scores. These scores are present in the `MS1 FEATURE` table. 

#### 1. Precursor  - Between MS1 Isotopes
Matrix is computed between all pairs of MS1 isotopes ([initializeMIPrecursorMatrix()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a1f8b7679adef935f1714df1786b85cbc)).
2. `VAR_MI_SCORE` = Mean of all entries in cross correlation matrix ([calcMIPrecursorScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a9b82ab79750c017c6302691dba9342a3)).

#### 2. Contrast - MS1 Isotopes Against Transitions 
Matrix is computed such that each row representing an MS1 isotope and each column representing a transition ([initializeMIPrecursorContrastMatrix()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#ac2bda700c7638c5387054d00cbe7bcf9)).
`VAR_MI_CONTRAST_SCORE` = Mean of all entries in cross correlation matrix [calcMIPrecursorContrastScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a2584d3d625d266ef3b60b7955dd16267)
    
#### 3. Combined - All vs All
Matrix contains scores from all possible pairs of transitions and MS1 isotopes. Transitions and MS1 isotopes make up both rows and columns ([initializeMIPrecursorCombinedMatrix()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#aeb59d6ba0724780dd0ff32249c87e2b9)).
`VAR_MI_COMBINED_SCORE` = Mean of all entries in cross correlation matrix ([calcMIPrecursorCombinedScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a08fe0710d921af4b5817b395a1a01946)).
 

## 2. Library Scores
Library scores are calculated by the driver function [calculateLibraryScores()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathScoring.html#a0198086c48fda4673c212fb3809ad7b0).
These scores compare values between the library and the found feature.

### Intensity Based Library Scores (`-use_library_score`)
These scores compare the intensity of the library transitions with the experimental intensity of the transitions. These scores are calculated by the driver function [calcLibraryScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#aecb418a307626533df348a30e31f5e65). These scoring functions are found in the OpenSwathAlgorithm [Scoring](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/Scoring_8h.html) and [StatsHelpers](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/StatsHelpers_8h.html) modules.

##### 1. `VAR_LIBRARY_MANHATTAN` 
[manhattanScoring()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath.html#a98920f3dc70b731b6b95d0abd070c34a)
takes the manhattan distance between the library transition vector and the experimental transition vector. Both vectors are square-rooted and normalized before the distance is taken. This score can be described as the following equation:

<img src="https://render.githubusercontent.com/render/math?math={\displaystyle\color{magenta}\sum_{i=0}^{i=N}\left|\frac{\sqrt{b_i}}{\sum_{j=0}^{j=N}\sqrt{b_j}} - \frac{\sqrt{x_i}}{\sum_{k=0}^{k=N}\sqrt{x_k}}\right|}}" width="200" height="100">

##### 2. `VAR_LIBRARY_DOTPROD` 
[dotprodScoring()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath.html#a479125b149c88231a4e3a97d6a8c0576)
takes the dot product between the library transition vector and the experimental transition vector. Both vectors are square-rooted and eucledian normalized before dotproduct is taken. This score can be described as the following equation:

<img src="https://render.githubusercontent.com/render/math?math={\color{magenta}\frac{\sqrt{B}}{\sqrt{\prod_{i=0}^{i=N}\sqrt{b_i}}} \cdot \frac{\sqrt X} {\sqrt{\prod_{j=0}^{j=N}\sqrt{X_j}}}" width="200" height="100">

##### 3. `VAR_LIBRARY_SANGLE` 
[SpectralAngle()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath_1_1Scoring.html#ab45dd49e3944deaeb33eeb6573d34b53)
takes the Acosine of the normalized dot product between the library and experimental intensity vectors. This score can be described as:

<img src="https://render.githubusercontent.com/render/math?math={\frac\color{magenta}{\sum_{i=0}^{i=N}b_i x_i}{\sqrt{\sum_{j=0}^{j=N}(b_i b_i)\sum_{k=0}^{k=N}(x_i x_i)}}}" width="200" height="100">

##### 4. `VAR_LIBRARY_RMSD` 
[NormalizedManhattanDist()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath_1_1Scoring.html#a8fc575469b797b4344f1bef4b05fabb9)
takes the normalized manhattan distance between the library and experimental intensity vectors. This score can be described by the following equation:

<img src="https://render.githubusercontent.com/render/math?math={\frac\color{magenta}\sqrt{\frac{1}{N}\sum{i=0}{i=N}\left|\frac{x_i}{\mu_x} - \frac{b_i}{\mu_l}\right|}}" width="200" height="100">

##### 5. `VAR_LIBRARY_ROOTMEANSQUARE` 
[RootMeanSquareDeviation()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath_1_1Scoring.html#a697d82073ca5cd299737fc6559528901)
This score take the RMSD between the library and experimental intensity vectors. Can be described as:

<img src="https://render.githubusercontent.com/render/math?math={\frac\color{magenta}\sqrt{\frac{\sum_{i=0}^{i=N}(x_i b_i)^2}{N}}}" width="200" height="100">

##### 6. `VAR_LIBRARY_CORR` 
[cor_pearson()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenSwath.html#ae9723e227cff096670229c72f6a2865e)
takes the pearson correlation between the library and experimental intensity vectors. Can be described as:

<img src="https://render.githubusercontent.com/render/math?math={\frac\color{magenta}\frac{\sum_{i=0}^{i=N}(x_i - \mu_X)(b_i - \mu_B)}{\sqrt{\sum_{i=0}^{i=N}(x_i - \mu_X)^2 \sum_{k=0}^{k=N}(b_i - \mu_B)^2}}}" width="200" height="100">

For the equations above:
- `B` is an array of transition library intensities, an element of this array is <code>b<sub>i</sub></code>
- `X` is an array of experimental transition intensities, an element of this array is <code>x<sub>i</sub><code>
- `N` is the length of `L` and `E`
- `\mu` is the mean of the array

### Retention Time Based Scores (`-use_rt_score`)
- `RT_SCORE`= This score computes the absolute difference between the normalized experimental retention time and the library retention time ([calcRTScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#aea1fac4fd4e54dcc17bc7571556005c6)).
- `VAR_NORM_RT_SCORE` = This score divides the `RT_SCORE` by the `rt_normalization_factor` (by default `-rt_normalization_factor` is 100)



## 3. Single Spectrum Scores
These scores use information in the spectrum at the peak apex of the chromatographic elution peak. These scores are computed with the driver function [calculateDIAScores()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathScoring.html#a7abd13dfa92a771ecb071efed03668e9) which calls functions in the [DIAScoring](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#details) and [DIAPreScoring](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DiaPrescore.html#details) modules.

### Isotope Based Scores (`-use_ms2_isotope_scores`)
#### Theoretical Spectrum Distance Scores
These scores compare each transition level feature with its theoretical isotope distribution. These scores are computed by the [score_with_isotopes()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#a2ab3bfdfa6cefac21756beb2b59df34f) function which calls the DIA prescoring [score()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DiaPrescore.html#aadf72e008c2be16e331ec256490d46e5) function.

The [score()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DiaPrescore.html#aadf72e008c2be16e331ec256490d46e5) function:

1. Create a theoretical "spectrum" with the isotope pattern based on the experimental m/z and intensity ([addSinglePeakIsotopes2Spec()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#a2ab3bfdfa6cefac21756beb2b59df34f)) for all transitions
    - The isotope pattern is based on the averagine isotope (see [getAveragineIsotopeDistribution()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#af6dd5110a00b481d65999e7274111b53))
2. Duplicate the created spectrum, one will be used for each score. 
1. Add preisotope intensities from each transition to each each of the theoretical spectra (([addPreisotopeWeights()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#a892f334e9c80805b1651eb3de295efda)))
    1. For theoretical spectrum #1 add zero weighted preisotope intensities (for Manhattan)
    1. For theoretical spectrum #2 add negatvely weighted preisotope intensities (for dot product)
1. For each theoretical m/z (each transition, each isotope), compute the summed intensity and the intensity weighted m/z value. This will return an array of intensities one for each theoretical m/z value (Using [integrateWindows()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#a7706b492ca2d67d9c49278bd81e2c3a4) which calls [integrateWindow()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#a225e2374eceb46b0d3ebcf84c344a23c))
2. Normalize the theoretical and experimental intensity arrays
    - Experimental: Sqaure root and divide by the sum of experimental intensities across transitions
    - Theoretical: Divide by sum of theoretical intensities across transitions 


`VAR_MANHATTAN_SCORE` = Manhattan distance between experimental and theoretical (zero weighted preisotope intensities) normalized intensity arrays. Normalization occurs by dividing by the sum of intensities across transitions. For the experimental spectrum normalization is proceeded by taking the square root of all intensities. 

`VAR_DOTPROD_SCORE` = Dot product between the experimental and theoretical (negatively weighted preisotope intensities) normalized intensity arrays. Experimental and theoretical use eucledian normalization. Rescale by the maximum positive and negative value *(Don't really know exactly what is happenning).*

#### Isotope Scores
- These scores compute the correlation of each fragment ion with the theoretical isotope distribution. These scores are computed by the [dia_isotope_scores](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#af5e1abf1162f15269d7d18e325875651), [diaIsotopeScoresSub_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#ad70eb8daeb5b7bbc5e47cf2114f77fbd) and [scoreIsotopePattern_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#a5b7563fac9cea05bbb8076beb5c565b4) driver functions.

Both of these scores use the intensity of each transition as recorded by the feature ([getFirstIsotopeRelativeIntesities](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#a1d4ed6beb661ea800f4e01cb9d028721)).
   
1. `VAR_ISOTOPE_CORRELATION_SCORE` = Pearson correlation of each transition level feature with its theoretical isotope distribution.
    1. For each transition, for each isotope determine its intensity ([integrateWindow](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#a225e2374eceb46b0d3ebcf84c344a23c). Each transition will have its own intensity array with each value representing an isotope.
    2. For each transition use compare (pearson correlation) the theoretical (from [CoarseIsotopePatternGenerator](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1CoarseIsotopePatternGenerator.html#details)) and experimental (from previous step) intensities ([scoreIsotopePattern_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#a5b7563fac9cea05bbb8076beb5c565b4) and [scoreIsotopePattern_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#ace7058aa2b876a47e0623a4091175b14)) 
    1. Multiply the correlation by the transition intensity and sum all the scores

2. `VAR_ISOTOPE_OVERLAP_SCORE`
    1. Check to see if there is an isotopic signal to the left of the experimental monoisotopic peak with a greater intensity than the experimental peak (this would suggest that the experimental monoisotopic m/z is actually the 2nd isotopic peak) --> If true increase nr_occurences by 1. (see [largePeaksBeforeFirstIsotope_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#a56ff8efb38cb21c40f0e9eb9dc717b04))
        - Number of moves to the left is determined by `-dia_nr_charges?`
    1. Multiply the nr_occurences by the transition intensity and sum all the scores

### Mass Difference Score
These score are computed by the ([dia_massdiff_score()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#a8fc9efeacf3033968ba344d64cba93d6)) driver function.
1. `VAR_MASSDEV_SCORE` = This score computes the difference in ppm of the experimental signal to the expected signal. 

### Ion Scores
These scores are computed by the [dia_by_ion_score](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#ab136b1a6e4b8b96bf4a372376bd889f4) driver function. 
1. `VAR_BSERIES_SCORE` = This score is the total number of $b$ ions found in the experimental spectrum for the peptide in question. An ion is classified as found if a signal intensity (computed by [integrateWindow](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#a225e2374eceb46b0d3ebcf84c344a23c)) is greater than a threshold (`DIAScoring::dia_byseries_intensity_min`, default=300) is determined to be present and the ppm difference of the intensity weighted signal and the theoretical ion m/z is less than (`DIAScoring::dia_byseries_ppm_diff`, default=10).
2. `VAR_YSERIES_SCORE` = Same as above, for $y$ ions.

### Precursor DIA Scores
These scores are computed by the [calculatePrecursorDIAScores()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathScoring.html#a7639cb39daf5a6b984ad33d526abed86) driver function. These scores are stored in the `FEATURE_MS1` table. 

#### Mass Difference Score
`VAR_MASSDEV_SCORE` = Mass difference (in ppm) between the library and experimental m/z. Experimental m/z is computed as the intensity weighted average m/z ([dia_ms1_massdiff_score()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#a318e058a039af684c16af560c6241e08)).

#### Isotope Scores
These scores are computed by [dia_ms1_isotope_scores()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#ad486fc7dd88a939466907630072243d5) if a peptide sequence is present and [dia_ms1_isotope_scores_averagine()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#ac25a5b4be58431e2c20c5881ff630066) if no sequence is present. 

1. If sequence is present ([dia_ms1_isotope_scores()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#ad486fc7dd88a939466907630072243d5))
    1. Fetch the intesity of each precursor isotopes [getIsotopeIntysFromExpSpec_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#ac943d8edb68b9632e369665aef43689b). Number of isotopes specified by `-DIAScoring::dia_nr_isotopes`
        1. `VAR_ISOTOPE_CORRELATION_SCORE` = For each isotope compare the theoretical and experimental intensities (([scoreIsotopePattern_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#a5b7563fac9cea05bbb8076beb5c565b4) and [scoreIsotopePattern_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#ace7058aa2b876a47e0623a4091175b14)) 
        2. `VAR_ISOTOPE_OVERLAP_SCORE` = Ratio between the intensity of a isotopic signal to the left of the experimental monoisotopic peak and the experimental intensity. ([largePeaksBeforeFirstIsotope_()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#a56ff8efb38cb21c40f0e9eb9dc717b04)).
        - This score tests `-dia_nr_charges` isotopes to the left and keeps the largest ratio (ratio with left isotope of the largest intensity)

2. If a sequence is not present use [dia_ms1_isotope_scores_averagine()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1DIAScoring.html#ac25a5b4be58431e2c20c5881ff630066), which has a similar workflow to above but uses the [CoarseIsotopePatternGenerator](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1CoarseIsotopePatternGenerator.html#details)) to generate the theoretical isotopic distribution.

### Ion Mobility Scores (`use_im_scores`)
These scores are computed by the [driftScoring()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1IonMobilityScoring.html#a1f96d6a6f0a3ea70bef8b22fc6efdde1) driver function. 

#### Ion Mobility Delta Scores
`VAR_IM_DELTA_SCORE` = Difference between the experimental and library ion mobility values. 
To compute this score: 
1. For each transition 
    1. compute the intensity weighted drift time [integrateDriftSpectrum()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#aefaf47302f654f6be343a93214dc7d49)
    1. Compute the delta IM abs(library_drift - experimental drift)
2. Take the mean delta im across all transitions 

`EXP_IM` = Mean Intensity weighted drift time (see above) across all transitions
`EXP_IM_WEIGHTED` = Weighted (transition intensity) mean drift time across all transitions

#### Ion Mobilogram Correlation and Shape Scores
These scores are based on the cross correlation of the ion mobilograms for the different transtions. It is computed in a similar manner to the retention time shape and coelution scores.

First we have to fetch the IM intensity array.
1. For each transtion, fetch the intensity weighted mobilogram ([integrateDriftSpectrum()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#aefaf47302f654f6be343a93214dc7d49)). This is an array of intensity across IM for each transition.
3. Compute the grid on which IM values lie ([computeGrid()](??)) and align ion mobilogram to the computed grid ([AlignToGrid()](??))
    - This step ensures that if one of the ion mobility scans is "blank" a zero value is added. Thus, after alignment all transitions intensity arrays are the same size. 
    - E.g. (IM, Intensity array): [(0.6, 1), (0.61,5), (0.63, 1)] --> [(0.6,1), (0.61,5), (0.62,0), (0.63,1)]
4. Compute the cross correlation matrix between all transitions ([initializeXCorrMatrix()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#ac15ddf5fe2ac1bc59405e4167b675472)
    - *Note: This is a different function signature from retention time cross correlation matrix however still computes the cross correlation in similar manner*
    
`VAR_IM_XCORR_SHAPE` = Mean of all entries in cross correlation matrix [calcXcorrShapeScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#aaebb8c2ee1463d0b8046feee3eef9b86)
`VAR_IM_XCORR_COELUTION` = Mean of all delays in cross correlation matrix + standard deviation of all delays  [calcXcorrCoelutionScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a7318a059862436d75501b17a048361c9)

### MS1 Ion Mobility Scores (`-use_im_scores`)
These scores use information on the precursor mobilogram. They are found in the `FEATURE_MS1` table. 

`VAR_IM_MS1_DELTA_SCORE` = Difference between the library and the experimental (from [integrateDriftSpectrum()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/namespaceOpenMS_1_1DIAHelpers.html#aefaf47302f654f6be343a93214dc7d49) ion mobility. ([driftScoringMS1](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1IonMobilityScoring.html#a414561672fb8c2e1c20e7bd072528e48)

The following two scores contrast the precursor mobilogram with the transition mobilograms. (See ion mobilogram correlation and shape scores for descripiton on how mobilogram is fetched).  Coelution and shape scores are computed for MS1 precursor against transitions (I don't think isotopes are included yet). ([initializeXCorrPrecursorContrastMatrix()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a8387bd61c9785ee16a332ea50db6a473))
1. `VAR_IM_XCORR_SHAPE_CONTRAST` = Mean of all entries in cross correlation matrix ([calcXcorrPrecursorContrastShapeScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a9edacb237a775bffe6a92a65b9750a68)).
2. `VAR_IM_XCORR_COELUTION` = Mean of all delays in cross correlation matrix + standard deviation of all delays ([calcXcorrPrecursorContrastCoelutionScore](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a9edacb237a775bffe6a92a65b9750a68))

## 4. Sonar Scores (`-use_sonar_scores`)
These scores are specific for sliding swath and are computed using the [computeSonarScores()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1SONARScoring.html#a8c9906189e9f2a62085ab1df699d8e86) driver function.

## 5. Unique Ion Signature Scores (`-use_uis_scores`)
- These scores are primarily used for identifying post translational modifications?
- They are computed by the driver function [scoreIdentification](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMFeatureFinderScoring.html#a09c3d81f9bc924dd0ae6135cee8d136a).

### Chromatographic Scores
These scores are computed using the driver function [calculateChromatographicIdScores()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathScoring.html#a807cc31971bd551e96cfe14bf1344d16).

#### Shape and Correlation Scores
These scores contrast the "identifying" vs "detecting" transitions. The cross correlation matrix is initialized using [initializeXCorrContrastMatrix()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a6cdd420b1df2750e792a44dd45dec8eb). 

`VAR_UIS_XCORR_SHAPE??` = Mean of all entries in cross correlation matrix [calcSeparateXcorrContrastShapeScore()
](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a80e8bd94c4d2dfacff9fe1921f1f85b0) (`--use_shape_score`)

`VAR_UIS_XCORR_CORRELATION??` =  Mean(all delays in cross correlation matrix) + stddev(all delays in cross correlation matrix) [calcSeparateXcorrContrastCoelutionScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a5757c61215cbb245bb2381c7eb6e15a5) (`-use_coelution_score`)

#### Signal-To-Noise Score (`-use_sn_score`)
`VAR_UIS_SN` = [calcSeparateSNScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a46eb3b7067b46f763c24c8b249463108)


#### MI Score (`-use_mi_score`)
The MI matrix is initialized with score is initialized with [initializeMIContrastMatrix()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a7ccaf23211518ca3e0b1c954835556d4)

`VAR_UIS_MI` = [calcSeparateMIContrastScore()
](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenSwath_1_1MRMScoring.html#a407fe23719e502f550050f4233799e16)

### Single Spectrum Scores (`use_dia_scores`)
These scores are computed with the driver function [calculateDIAIdScores()
](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1OpenSwathScoring.html#ad45525b8c2dc29d896c87baa3976d809) only on the identification transitions. Scores computed are similar to in the main single spectrum scores section.


## 6. Intensity Score (`use_intensity_score`)
This score is computed in place in the  [scorePeakgroups()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1MRMFeatureFinderScoring.html#aaec8671f2bd6828b3deceb16e57fc441) method. Currently a comment, not sure if really want these intensity scores.
`VAR_INTENSITY_SCORE` = Peak Group Intensity (as computed by feature finder) / Total XIC

## 7. Elution Model Score (`-use_elution_model_score`)
Computed using [calcElutionFitScore()](https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/nightly/html/classOpenMS_1_1EmgScoring.html#ac5822ffcd9928f92293073d490c79f4b). Not currently working with mrmfeature

`VAR_ELUTION_MODE_SCORE`