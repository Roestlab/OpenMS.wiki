<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 5px;word-break:normal;}
.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-0pky{border-color:inherit;text-align:left;vertical-align:top}
.tg .tg-0lax{text-align:left;vertical-align:top}
</style>
<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky">OSW Flag</th>
    <th class="tg-0pky">Score</th>
    <th class="tg-0pky">MS Level</th>
    <th class="tg-0pky">Description</th>
    <th class="tg-0pky">Range</th>
    <th class="tg-0pky">Best Score</th>
    <th class="tg-0pky">More Info</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky" rowspan="2"><span style="font-weight:400;font-style:normal">use_shape_score</span><br></td>
    <td class="tg-0pky">VAR_XCORR_SHAPE</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky">Mean of all entries in cross correlation matrix (matrix contains correlations between all pairwise transitions)</td>
    <td class="tg-0pky">(0, 1)</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky">Link</td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_XCORR_SHAPE_WEIGHTED</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Intensity weighted mean of all intensities in cross correlation matrix (matrix contains correlations between all pairwise transitions)</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">use_coelution_score</td>
    <td class="tg-0pky">VAR_XCORR_COELUTION</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky">Mean of all delays in cross correlation delay matrix (matrix contains delays between all pairwise transitions)</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky" rowspan="6"><span style="font-weight:400;font-style:normal">use_ms1_correlation</span></td>
    <td class="tg-0pky">VAR_XCORR_SHAPE</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky">Mean of all entries in cross correlation matrix (matrix contains contains correlations between all pairwise MS1 isotopes)</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_XCORR_COELUTION</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky">Mean of all delays in cross correlation delay matrix (matrix contains delays between all pairwise MS1 isotopes)</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_XCORR_SHAPE_CONTRAST</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Mean of all entries in cross correlation matrix (matrix</span> contains correlations with MS1 isotopes as rows and MS2 transitions as columns)</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_XCORR_COELUTION_CONTRAST</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Mean of all delays in cross correlation delay matrix (matrix contains delays with MS1 isotopes as rows and MS2 transitions as columns)</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_XCORR_SHAPE_COMBINED</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Mean of all entries in cross correlation matrix (matrix contains correlation between all pairwise feature transitions (MS1 + MS2 level)</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_XCORR_COELUTION_COMBINED</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Mean of all delays in cross correlation matrix (matrix contains correlation between all pairwise feature transitions (MS1 + MS2 level)</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky" rowspan="2">use_rt_score</td>
    <td class="tg-0pky">RT_SCORE</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">Absolute difference between the normalized experimental retention time and the library retention time</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_NORM_RT_SCORE</td>
    <td class="tg-0lax">2</td>
    <td class="tg-0lax">Divide RT score by rt_normalization_factor</td>
    <td class="tg-0lax">(0,1)</td>
    <td class="tg-0lax">0</td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0pky" rowspan="4">use_library_score</td>
    <td class="tg-0pky">VAR_LIBRARY_MANHATTAN</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">Manhattan distance between the library transition intensity vector and the experimental transition intensity vector</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_LIBRARY_DOTPROD</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">Dot product between the library transition intensity vector and the experimental transition intensity vector</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_LIBRARY_SANGLE</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">Acosine of the normalized dot product between the library transition intensity vector and the experimental transition intensity vector</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_LIBRARY_RMSD</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">Normalized manhattan distance between the library transition intensity vector and the experimental transition intensity vector</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">use_total_xic_score</span></td>
    <td class="tg-0lax">TOTAL_XIC</td>
    <td class="tg-0lax">2</td>
    <td class="tg-0lax">Total intensity based on feature finding</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">use_intensity_score</span></td>
    <td class="tg-0pky">VAR_INTENSITY_SCORE</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">Intensity of feature / total_XIC</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">use_nr_peaks_score</span></td>
    <td class="tg-0pky">NR_PEAKS</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">Number of transitions in peak group</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">use_sn_score</span></td>
    <td class="tg-0pky">VAR_LOG_SN_SCORE</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">log(S/N) score</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky" rowspan="2"><span style="font-weight:400;font-style:normal">use_mi_score</span></td>
    <td class="tg-0pky">VAR_MI_SCORE</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">Mean of all entries in mutual information (MI) matrix (matrix contains pairwise MI scores between all pairwise transitions)</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_MI_WEIGHTED_SCORE</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Intensity weighted mean of all entries in mutual information (MI) matrix (matrix contains pairwise MI scores between all pairwise transitions)</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky" rowspan="2"><span style="font-weight:400;font-style:normal">use_total_mi_score</span></td>
    <td class="tg-0pky">TOTAL_MI</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">TODO</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_MI_RATIO_SCORE</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">VAR_MI_SCORE / TOTAL_MI<br></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky" rowspan="3"><span style="font-weight:400;font-style:normal">use_ms1_mi</span></td>
    <td class="tg-0pky">VAR_MI_SCORE</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Mean of all entries in mutual information (MI) matrix (matrix contains pairwise MI scores between all MS1 isotopes)</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_MI_CONTRAST_SCORE</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Mean of all entries in mutual information (MI) matrix (matrix contains MI scores with MS1 isotopes as rows and MS2 transitions as columns)</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_MI_COMBINED_SCORE</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Mean of all delays in mutual information (MI) matrix (matrix contains correlation between all pairwise feature transitions (MS1 + MS2 level)</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky" rowspan="3">use_ion_mobility_scores</td>
    <td class="tg-0pky">VAR_IM_DELTA_SCORE</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">Absolute difference between experimental and library ion mobility</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_IM_XCORR_SHAPE</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">Mean of all entries in cross correlation matrix (matrix contains correlations between all pairwise transitions)</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_IM_XCORR_COELUTION</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">Mean of all delays in cross correlation delay matrix (matrix contains delays between all pairwise transitions)</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="3">use_ion_mobility_scores<br>enable_ms1</td>
    <td class="tg-0lax">VAR_IM_MS1_DELTA_SCORE</td>
    <td class="tg-0lax">1</td>
    <td class="tg-0lax">MS1 level difference between library and experimental ion mobility</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_IM_XCORR_SHAPE_CONTRAST</td>
    <td class="tg-0lax">1</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">Mean of all entries in cross correlation matrix (matrix</span> contains correlations with MS1 isotopes as rows and MS2 transitions as columns)</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_IM_XCORR_COELUTION_CONTRAST</td>
    <td class="tg-0lax">1</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">Mean of all delays in cross correlation delay matrix (matrix contains delays with MS1 isotopes as rows and MS2 transitions as columns)</span></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0pky" rowspan="3"><span style="font-weight:400;font-style:normal">use_ms1_fullscan</span></td>
    <td class="tg-0pky">VAR_MS1_PPM_DIFF</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_MS1_ISOTOPE_CORRELATION</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">VAR_MS1_ISOTOPE_OVERLAP</td>
    <td class="tg-0pky">1</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="2"><span style="font-weight:400;font-style:normal">use_dia_scores</span></td>
    <td class="tg-0lax">VAR_MASSDEV_SCORE</td>
    <td class="tg-0lax">2</td>
    <td class="tg-0lax">Absolute difference in ppm between experimental and expected signal</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_MASSDEV_SCORE_WEIGHTED</td>
    <td class="tg-0lax">2</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="2">use_dia_scores<br>use_ionseries_scores</td>
    <td class="tg-0lax">VAR_BSERIES_SCORE</td>
    <td class="tg-0lax">2</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_YSERIES_SCORE</td>
    <td class="tg-0lax">2</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0pky" rowspan="4"><span style="font-weight:400;font-style:normal">use_dia_scores</span><br><span style="font-weight:400;font-style:normal">use_ms2_isotope_scores</span></td>
    <td class="tg-0pky">VAR_MANHATTAN_SCORE</td>
    <td class="tg-0pky">2</td>
    <td class="tg-0pky">Manhattan distance between experimental and theoretical normalized intensity arrays of all isotopes of each MS2 transition in a single spectrum</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_DOTPROD_SCORE</td>
    <td class="tg-0lax">2</td>
    <td class="tg-0lax">Dot product between experimental and theoretical normalized intensity arrays of all isotopes of each MS2 transition in a single spectrum</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_ISOTOPE_CORRELATION_SCORE</td>
    <td class="tg-0lax">2</td>
    <td class="tg-0lax">Pearson correlation of each transition level feature's isotopic envelope and its theoretical isotopic envelope (compare intensities) </td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_ISOTOPE_OVERLAP_SCORE</td>
    <td class="tg-0lax">2</td>
    <td class="tg-0lax">Number of isotopes found to the left of the transition (suggesting transition is not the monoisotopic peak)</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="6"><span style="font-weight:400;font-style:normal">use_sonar_scores</span></td>
    <td class="tg-0lax">VAR_SONAR_LAG</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_SONAR_SHAPE</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_SONAR_LOG_SN</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_SONAR_LOG_DIFF</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_SONAR_LOG_TREND</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax">VAR_SONAR_RSQ</td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">use_uis_scores</span></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
</tbody>
</table>