This chart provides some basic information on scores. Please refer to the [[Scoring]] page for more information on scores.
<table>
<thead>
  <tr>
    <th>OSW Flag</th>
    <th>Score</th>
    <th>MS Level</th>
    <th>Description</th>
    <th>Range</th>
    <th>Best Score</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2"><a href="Scoring#shape-scores--use_shape_score">use_shape_score</a><br></td>
    <td>VAR_XCORR_SHAPE</td>
    <td>1</td>
    <td>Mean of all entries in cross correlation matrix (matrix contains correlations between all pairwise transitions)</td>
    <td>(0, 1)</td>
    <td>1</td>
  </tr>
  <tr>
    <td>VAR_XCORR_SHAPE_WEIGHTED</td>
    <td>2</td>
    <td>Intensity weighted mean of all intensities in cross correlation matrix (matrix contains correlations between all pairwise transitions)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>use_coelution_score</td>
    <td>VAR_XCORR_COELUTION</td>
    <td>1</td>
    <td>Mean of all delays in cross correlation delay matrix (matrix contains delays between all pairwise transitions)</td>
    <td>(0, NUM_RT_POINTS)</td>
    <td>0</td>
  </tr>
  <tr>
    <td rowspan="6">use_ms1_correlation</td>
    <td>VAR_XCORR_SHAPE</td>
    <td>1</td>
    <td>Mean of all entries in cross correlation matrix (matrix contains contains correlations between all pairwise MS1 isotopes)</td>
    <td>(0,1)</td>
    <td>1</td>
  </tr>
  <tr>
    <td>VAR_XCORR_COELUTION</td>
    <td>1</td>
    <td>Mean of all delays in cross correlation delay matrix (matrix contains delays between all pairwise MS1 isotopes)</td>
    <td>(0, NUM_RT_POINTS)</td>
    <td>0</td>
  </tr>
  <tr>
    <td>VAR_XCORR_SHAPE_CONTRAST</td>
    <td>1</td>
    <td>Mean of all entries in cross correlation matrix (matrix contains correlations with MS1 isotopes as rows and MS2 transitions as columns)</td>
    <td>(0,1)</td>
    <td>1</td>
  </tr>
  <tr>
    <td>VAR_XCORR_COELUTION_CONTRAST</td>
    <td>1</td>
    <td>Mean of all delays in cross correlation delay matrix (matrix contains delays with MS1 isotopes as rows and MS2 transitions as columns)</td>
    <td>(0, NUM_RT_POINTS)</td>
    <td>0</td>
  </tr>
  <tr>
    <td>VAR_XCORR_SHAPE_COMBINED</td>
    <td>1</td>
    <td>Mean of all entries in cross correlation matrix (matrix contains correlation between all pairwise feature transitions (MS1 + MS2 level)</td>
    <td>(0,1)</td>
    <td>1</td>
  </tr>
  <tr>
    <td>VAR_XCORR_COELUTION_COMBINED</td>
    <td>1</td>
    <td>Mean of all delays in cross correlation matrix (matrix contains correlation between all pairwise feature transitions (MS1 + MS2 level)</td>
    <td>(0, NUM_RT_POINTS)</td>
    <td>0</td>
  </tr>
  <tr>
    <td rowspan="2">use_rt_score</td>
    <td>RT_SCORE</td>
    <td>2</td>
    <td>Absolute difference between the normalized experimental retention time and the library retention time</td>
    <td></td>
    <td>0</td>
  </tr>
  <tr>
    <td>VAR_NORM_RT_SCORE</td>
    <td>2</td>
    <td>Divide RT score by rt_normalization_factor</td>
    <td>(0,1)</td>
    <td>0</td>
  </tr>
  <tr>
    <td rowspan="4">use_library_score</td>
    <td>VAR_LIBRARY_MANHATTAN</td>
    <td>2</td>
    <td>Manhattan distance between the library transition intensity vector and the experimental transition intensity vector</td>
    <td>(0, inf)</td>
    <td>0</td>
  </tr>
  <tr>
    <td>VAR_LIBRARY_DOTPROD</td>
    <td>2</td>
    <td>Dot product between the library transition intensity vector and the experimental transition intensity vector</td>
    <td>(0, 1)</td>
    <td>1</td>
  </tr>
  <tr>
    <td>VAR_LIBRARY_SANGLE</td>
    <td>2</td>
    <td>Acosine of the normalized dot product between the library transition intensity vector and the experimental transition intensity vector</td>
    <td>(0,pi/2 (~1.57)</td>
    <td>0</td>
  </tr>
  <tr>
    <td>VAR_LIBRARY_RMSD</td>
    <td>2</td>
    <td>Normalized manhattan distance between the library transition intensity vector and the experimental transition intensity vector</td>
    <td>(0,1)</td>
    <td>0</td>
  </tr>
  <tr>
    <td>use_total_xic_score</td>
    <td>TOTAL_XIC</td>
    <td>2</td>
    <td>Total intensity based on feature finding</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>use_intensity_score</td>
    <td>VAR_INTENSITY_SCORE</td>
    <td>2</td>
    <td>Intensity of feature / total_XIC</td>
    <td>(0,1)</td>
    <td>1?</td>
  </tr>
  <tr>
    <td>use_nr_peaks_score</td>
    <td>NR_PEAKS</td>
    <td>2</td>
    <td>Number of transitions in peak group</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>use_sn_score</td>
    <td>VAR_LOG_SN_SCORE</td>
    <td>2</td>
    <td>log(S/N) score</td>
    <td>(0, inf)</td>
    <td>inf</td>
  </tr>
  <tr>
    <td rowspan="2">use_mi_score</td>
    <td>VAR_MI_SCORE</td>
    <td>2</td>
    <td>Mean of all entries in mutual information (MI) matrix (matrix contains pairwise MI scores between all pairwise transitions)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>VAR_MI_WEIGHTED_SCORE</td>
    <td>2</td>
    <td>Intensity weighted mean of all entries in mutual information (MI) matrix (matrix contains pairwise MI scores between all pairwise transitions)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">use_total_mi_score</td>
    <td>TOTAL_MI</td>
    <td>2</td>
    <td>TODO</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>VAR_MI_RATIO_SCORE</td>
    <td>2</td>
    <td>VAR_MI_SCORE / TOTAL_MI<br></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="3">use_ms1_mi</td>
    <td>VAR_MI_SCORE</td>
    <td>1</td>
    <td>Mean of all entries in mutual information (MI) matrix (matrix contains pairwise MI scores between all MS1 isotopes)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>VAR_MI_CONTRAST_SCORE</td>
    <td>1</td>
    <td>Mean of all entries in mutual information (MI) matrix (matrix contains MI scores with MS1 isotopes as rows and MS2 transitions as columns)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>VAR_MI_COMBINED_SCORE</td>
    <td>1</td>
    <td>Mean of all delays in mutual information (MI) matrix (matrix contains correlation between all pairwise feature transitions (MS1 + MS2 level)</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="3">use_ion_mobility_scores</td>
    <td>VAR_IM_DELTA_SCORE</td>
    <td>2</td>
    <td>Absolute difference between experimental and library ion mobility</td>
    <td>(0, RANGE_IM)</td>
    <td>0</td>
  </tr>
  <tr>
    <td>VAR_IM_XCORR_SHAPE</td>
    <td>2</td>
    <td>Mean of all entries in cross correlation matrix (matrix contains correlations between all pairwise transitions)</td>
    <td>(0, 1)</td>
    <td>1</td>
  </tr>
  <tr>
    <td>VAR_IM_XCORR_COELUTION</td>
    <td>2</td>
    <td>Mean of all delays in cross correlation delay matrix (matrix contains delays between all pairwise transitions)</td>
    <td>(0, RANGE_IM)</td>
    <td>0</td>
  </tr>
  <tr>
    <td rowspan="3">use_ion_mobility_scores<br>enable_ms1</td>
    <td>VAR_IM_MS1_DELTA_SCORE</td>
    <td>1</td>
    <td>MS1 level difference between library and experimental ion mobility</td>
    <td>(0, RANGE_IM)</td>
    <td>0</td>
  </tr>
  <tr>
    <td>VAR_IM_XCORR_SHAPE_CONTRAST</td>
    <td>1</td>
    <td>Mean of all entries in cross correlation matrix (matrix contains correlations with MS1 isotopes as rows and MS2 transitions as columns)</td>
    <td>(0,1)</td>
    <td>1</td>
  </tr>
  <tr>
    <td>VAR_IM_XCORR_COELUTION_CONTRAST</td>
    <td>1</td>
    <td>Mean of all delays in cross correlation delay matrix (matrix contains delays with MS1 isotopes as rows and MS2 transitions as columns)</td>
    <td>(0, RANGE_IM)</td>
    <td>0</td>
  </tr>
  <tr>
    <td rowspan="3">use_ms1_fullscan</td>
    <td>VAR_MS1_PPM_DIFF</td>
    <td>1</td>
    <td>Difference in PPM between library and experimental m/z</td>
    <td>(0, inf)</td>
    <td>0</td>
  </tr>
  <tr>
    <td>VAR_MS1_ISOTOPE_CORRELATION</td>
    <td>1</td>
    <td>Pearson correlation of each transition level feature's isotopic envelope and its theoretical isotopic envelope (compare intensities)?? (MS1 Level)</td>
    <td>(0,1)</td>
    <td>1</td>
  </tr>
  <tr>
    <td>VAR_MS1_ISOTOPE_OVERLAP</td>
    <td>1</td>
    <td>Number of isotopes found to the left of the transition (suggesting transition is not the monoisotopic peak) ??</td>
    <td>(0, 1)??</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="2">use_dia_scores</td>
    <td>VAR_MASSDEV_SCORE</td>
    <td>2</td>
    <td>Absolute difference in ppm between experimental and expected signal</td>
    <td>(0, MAX(MS1_EXTRACTION))</td>
    <td></td>
  </tr>
  <tr>
    <td>VAR_MASSDEV_SCORE_WEIGHTED</td>
    <td>2</td>
    <td>TODO</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">use_dia_scores<br>use_ionseries_scores</td>
    <td>VAR_BSERIES_SCORE</td>
    <td>2</td>
    <td>Number of B ions matched</td>
    <td>(0, NUM_LIB_B_IONS)</td>
    <td>NUM_LIB_B_IONS</td>
  </tr>
  <tr>
    <td>VAR_YSERIES_SCORE</td>
    <td>2</td>
    <td>Number of Y ions matched</td>
    <td>(0, NUM_LIB_Y_IONS)</td>
    <td>(0, NUM_LIB_Y_IONS)</td>
  </tr>
  <tr>
    <td rowspan="4">use_dia_scores<br>use_ms2_isotope_scores</td>
    <td>VAR_MANHATTAN_SCORE</td>
    <td>2</td>
    <td>Manhattan distance between experimental and theoretical normalized intensity arrays of all isotopes of each MS2 transition in a single spectrum</td>
    <td>(0, inf)?</td>
    <td>0?</td>
  </tr>
  <tr>
    <td>VAR_DOTPROD_SCORE</td>
    <td>2</td>
    <td>Dot product between experimental and theoretical normalized intensity arrays of all isotopes of each MS2 transition in a single spectrum</td>
    <td>(0, 1)?</td>
    <td>1?</td>
  </tr>
  <tr>
    <td>VAR_ISOTOPE_CORRELATION_SCORE</td>
    <td>2</td>
    <td>Pearson correlation of each transition level feature's isotopic envelope and its theoretical isotopic envelope (compare intensities) </td>
    <td>(0, 1)</td>
    <td>1</td>
  </tr>
  <tr>
    <td>VAR_ISOTOPE_OVERLAP_SCORE</td>
    <td>2</td>
    <td>Number of isotopes found to the left of the transition (suggesting transition is not the monoisotopic peak)</td>
    <td>(0, 1)??</td>
    <td>0</td>
  </tr>
  <tr>
    <td rowspan="6">use_sonar_scores</td>
    <td>VAR_SONAR_LAG</td>
    <td>2</td>
    <td>TODO</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>VAR_SONAR_SHAPE</td>
    <td>2</td>
    <td>TODO</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>VAR_SONAR_LOG_SN</td>
    <td>2</td>
    <td>TODO</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>VAR_SONAR_LOG_DIFF</td>
    <td>2</td>
    <td>TODO</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>VAR_SONAR_LOG_TREND</td>
    <td>2</td>
    <td>TODO</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>VAR_SONAR_RSQ</td>
    <td>2</td>
    <td>TODO</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>use_uis_scores</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</tbody>
</table>