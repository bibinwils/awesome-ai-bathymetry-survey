# Multi-Platform AI Bathymetry: A Survey of Learning from Satellites, ICESat-2, SAR, UAVs and Uncrewed Surface Vessels, with the SOUNDCHECK Protocol

Companion repository for the survey *Multi-Platform AI Bathymetry: A Survey of Learning from Satellites, ICESat-2, SAR, UAVs and Uncrewed Surface Vessels, with the SOUNDCHECK Protocol* by Dr Bibin Wilson (2027). It holds the paper list, every table of the survey in machine-readable form, the figures, and queries for running a comparable search.

## Contents

- [Paper list](#paper-list): all 163 works cited in the survey, newest first, with arXiv and DOI links.
- `references.csv`: the same references with year, type (journal or proceedings, arXiv-only, other), arXiv ID and DOI.
- `references.bib`: the same references as BibTeX (`@misc` entries; check fields before reuse).
- `tables/`: every table in the paper as CSV, with its caption in the first row. Numbers in the tables are as reported by the original authors, not re-run.
- `figures/`: the figures of the paper (PDF).
- `search/`: keyword queries and `search_counts.py`, which counts matching records on arXiv and OpenAlex. They were written after the literature was collected, so that readers can run a comparable search; they were not used to build the corpus.

## SOUNDCHECK reporting checklist and scorecard

The survey proposes SOUNDCHECK, a ten-item reporting protocol for machine-learning bathymetry on any platform (Section 13). Its items are spatially blocked splits (S), optical and environmental strata (O), uncertainty and its calibration (U), noise and provenance of labels (N), vertical datum and tide (D), cross-domain transfer (C-t), the share of points within IHO S-44 total vertical uncertainty for a stated order (H), errors by depth bin (E), comparison with Stumpf or Lyzenga and random-forest baselines (C-b), and open, costed release (K); Basic, Standard and Full compliance levels are defined in Section 13.3. The items, what to report and why are in [`tables/table-8.csv`](tables/table-8.csv), and the fill-in checklist is in Section 13.4. The scorecard in [`tables/table-9.csv`](tables/table-9.csv) applies the protocol retrospectively to ten learning studies, all scored from the main text of the paper; supplements were not read. The scoring rules are in Section 13.5. The scores are the survey author's reading, not the original authors' assessment. SOUNDCHECK is a proposal and has not been tested by independent groups.

## Tables

| File | Caption | Rows |
| --- | --- | --- |
| [table-1](tables/table-1.csv) | Table 1. Positioning of this survey against existing reviews of shallow-water bathymetry. | 16 |
| [table-2](tables/table-2.csv) | Table 2. Cross-platform error budget by measurement principle. Depth ranges are indicative values from the cited sources and depend strongly on site conditions. | 6 |
| [table-3](tables/table-3.csv) | Table 3. Platform characteristics that matter for learning. | 9 |
| [table-4](tables/table-4.csv) | Table 4. Representative methods on the three taxonomy axes (P sensing physics, S supervision source, F fusion level). Each method is placed once, by its main contribution, so a study coded F2, F4 or F5 here can reappear under label transfer in Table 5; model family is an attribute, not an axis. P2 is added as a second physics where ICESat-2 photons or ATL24 depths train the imagery model; lidar and sonar depths used only as labels appear on the S axis alone. Rows 1 to 4, 8, 9, 16, 19, 22, 24, 26 to 28, 30, 31, 35, 36, 38, 39, 42, 44 and 47 were coded from abstracts or other summary pages, the others from the full text. | 47 |
| [table-5](tables/table-5.csv) | Table 5. Cross-platform fusion patterns, with the platform that supplies labels or priors and the main risk of each. | 9 |
| [table-6](tables/table-6.csv) | Table 6. Shared datasets and reference sources for AI bathymetry. | 9 |
| [table-7](tables/table-7.csv) | Table 7. Reported accuracy across platforms, as reported by the authors and not re-run. Rows are not directly comparable, because sites, depth ranges, reference data and validation splits differ. The rows after [101] rest mainly on the abstracts of 2021 to 2026 studies, with details from the full text for some; n/r means not reported in the material read. | 27 |
| [table-8](tables/table-8.csv) | Table 8. The ten SOUNDCHECK items, what each asks authors to report, and why. | 10 |
| [table-9](tables/table-9.csv) | Table 9. SOUNDCHECK scores for ten learning studies of Table 7, applied retrospectively (Y reported in substance, P partly reported, – not found in the material read, n.a. not applicable). | 10 |

## Running a comparable search

```
python3 search/search_counts.py search/queries.json --since 2015-01-01 --until 2026-12-20
```

The script needs only the Python standard library and network access to export.arxiv.org and api.openalex.org. It counts records published between the two dates.

## Contributing

Corrections, missing papers and new results are welcome as issues or pull requests. Please cite the original paper for every number you add.

## Citation

```
@misc{wilson2027aibathymetry,
  title  = {{Multi-Platform AI Bathymetry: A Survey of Learning from Satellites, ICESat-2, SAR, UAVs and Uncrewed Surface Vessels, with the SOUNDCHECK Protocol}},
  author = {Bibin Wilson},
  year   = {2027},
  url    = {https://github.com/bibinwils/awesome-ai-bathymetry-survey}
}
```

## Paper list

### 2026

- [1] D. Liu, Y. Shi, H. Fang, "A review on bathymetric inversion research based on deep learning models and remote sensing images," Remote Sensing, vol. 18, no. 5, art. 720, 2026. doi:10.3390/rs18050720. [DOI](https://doi.org/10.3390/rs18050720)
- [24] H.-J. Hsu, J. Moortgat, "From local training to large-scale mapping: A comparative assessment of machine learning and deep learning for transferable satellite-derived bathymetry," Remote Sensing, vol. 18, no. 11, art. 1768, 2026. doi:10.3390/rs18111768; arXiv:2606.02764. [arXiv](https://arxiv.org/abs/2606.02764) · [DOI](https://doi.org/10.3390/rs18111768)
- [25] J. Wang, G. Zhang, S. Xing, X. Geng, Z. Liu, X. Zhang, J. Wang, "Physics-informed neural network for bathymetry inversion coupling seafloor slope effects and radiative transfer constraints using ICESat-2 and Sentinel-2 data," Remote Sensing, vol. 18, no. 9, art. 1291, 2026. doi:10.3390/rs18091291. [DOI](https://doi.org/10.3390/rs18091291)
- [48] B. Wilson, V. Bevin, K. R. Ragesh, M. Sanjay, S. Vineeth, P. V. Ananthakrishnan, V. Rishikesh, "What survives extreme compression? Vision-language embedding alignment at microcontroller scale," arXiv:2603.00136, 2026. [arXiv](https://arxiv.org/abs/2603.00136)
- [52] NOAA Integrated Ocean and Coastal Mapping, Standard Ocean Mapping Protocol (April 2024): Draft satellite-derived bathymetry addendum to Chapters 1 and 2 (draft dated January 2026), released for public comment in 2026, https://iocm.noaa.gov/standards/standard-ocean-mapping-protocol.html.
- [60] S. Roy Chowdhury, A. Radhakrishnan, H. Subramoni, "From bands to depth: Understanding bathymetry decisions on Sentinel-2," in Proc. IEEE/CVF Winter Conference on Applications of Computer Vision (WACV), pp. 2063-2072, 2026. doi:10.1109/WACV61042.2026.00205; arXiv:2601.12636 (preprint version with H.-J. Hsu and J. Moortgat as further authors). [arXiv](https://arxiv.org/abs/2601.12636) · [DOI](https://doi.org/10.1109/WACV61042.2026.00205)
- [71] H. Sun, Z. Wang, B. Liang, H. Xu, W. Yao, Y. Qu, D. Zhao, "Coastal bathymetry mapping from heterogeneous-density ICESat-2 ATL03 photon point clouds using position-adaptive convolution PointNet++," Applied Ocean Research, vol. 176, art. 105301, 2026. doi:10.1016/j.apor.2026.105301. [DOI](https://doi.org/10.1016/j.apor.2026.105301)
- [77] Y. Wei, Y. Yue, S. Liu, Z. Yang, "A spatial-domain crest-line tracking method for swell-based shallow-water bathymetry retrieval from Sentinel-1 SAR imagery," Remote Sensing, vol. 18, no. 20, art. 3534, 2026. doi:10.3390/rs18203534. [DOI](https://doi.org/10.3390/rs18203534)
- [83] R. Han, Y. Hong, X. Han, Y. Zhang, S. Hu, Y. Huan, X. Cui, X. Li, "A hybrid CUBE-IForest approach for outlier detection in multibeam bathymetry," Journal of Marine Science and Engineering, vol. 14, no. 3, art. 285, 2026. doi:10.3390/jmse14030285. [DOI](https://doi.org/10.3390/jmse14030285)
- [86] H. Li, L. He, H. Li, Z. Zhang, Z. Cui, "Point-DCA-enhanced deep learning network for photon signal classification in UAV-based photon-counting LiDAR bathymetry," IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, vol. 19, pp. 15529-15540, 2026. doi:10.1109/JSTARS.2026.3688955. [DOI](https://doi.org/10.1109/JSTARS.2026.3688955)
- [90] T. Uno, S. Kobayashi, "Refraction-aware Gaussian splatting for shallow water bathymetry from UAV imagery," ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences, vol. XI-2-2026, pp. 605-614, 2026. doi:10.5194/isprs-annals-XI-2-2026-605-2026. [DOI](https://doi.org/10.5194/isprs-annals-XI-2-2026-605-2026)
- [94] H. Sybilski, A. Fryśkowska-Skibniewska, P. Jaczewska, "Multi-level multi-sensor data fusion in bathymetric modeling: A systematic review," Sustainability, vol. 18, no. 17, art. 8784, 2026. doi:10.3390/su18178784. [DOI](https://doi.org/10.3390/su18178784)
- [98] V.-J. Stamer, P. Agrafiotis, B. Rasti, B. Demir, "OceanMAE: A foundation model for ocean remote sensing," arXiv:2604.08171, 2026. [arXiv](https://arxiv.org/abs/2604.08171)
- [101] M. Saeed, M. H. Alhosani, D. Mikhaylov, Y. F. Al Wahedi, "Satellite-derived bathymetry of Arabian Gulf ports under leakage-free validation: A multi-site benchmark of empirical, machine-learning and deep-learning models against 285,000 multibeam soundings, with an outlook for UAE waters," arXiv:2610.33609, 2026. [arXiv](https://arxiv.org/abs/2610.33609)
- [103] P. Belbase, P. Belbase, "Satellite-derived bathymetry using multi-sensor remote sensing: Principles, sensors, physics-based models, artificial intelligence, ICESat-2 integration, and future perspectives," SSRN preprint (not peer reviewed), 2026. doi:10.2139/ssrn.7289478. [DOI](https://doi.org/10.2139/ssrn.7289478)
- [104] N. A. Speciale, M. Lo Brutto, G. Ciraolo, A. Maltese, "Review of bathymetric surveying and mapping techniques," Remote Sensing, vol. 18, no. 23, art. 4212, 2026. doi:10.3390/rs18234212. [DOI](https://doi.org/10.3390/rs18234212)
- [107] L. A. Magruder, C. E. Parrish, J. Perry, J. P. Swinski, M. Holwill, A. To, K. Kief, "ATLAS/ICESat-2 L3A Along Track Coastal and Nearshore Bathymetry (ATL24), Version 3," data set, NASA National Snow and Ice Data Center Distributed Active Archive Center (NSIDC DAAC), Boulder, Colorado, 2026, accessed December 2026. doi:10.5067/ATLAS/ATL24.003. [DOI](https://doi.org/10.5067/ATLAS/ATL24.003)
- [108] G. Dandabathula, O. S. Ghatage, S. Roy, S. Yadav, A. K. Bera, S. K. Srivastav, "Quantitative validation of ICESat-2 ATL24 in shallow marine environments using reference-grade bathymetric data," Marine Geodesy, vol. 49, no. 5, pp. 767-797, 2026 (online December 2025). doi:10.1080/01490419.2025.2608329. [DOI](https://doi.org/10.1080/01490419.2025.2608329)
- [109] S. Loyer, E. Lebreton, R. Piedevache, J. Aval, N. Thomas, S. Guéguen et al., "Satellite-derived bathymetry and total vertical uncertainties analysis using the Bathysat processing chain," The International Hydrographic Review, vol. 32, no. 2, pp. 95-117, 2026. doi:10.58440/ihr-32-2-a11. [DOI](https://doi.org/10.58440/ihr-32-2-a11)
- [120] K. Kabiri, "Satellite-derived bathymetry using multi-temporal Sentinel-2 stacks and Monte Carlo deep learning: A case study of Qeshm Island, Persian Gulf," Estuarine, Coastal and Shelf Science, vol. 344, art. 110369, 2026. doi:10.1016/j.ecss.2026.110369. [DOI](https://doi.org/10.1016/j.ecss.2026.110369)
- [121] Y. Wang, X. He, Y. Bai, T. Li, X. Jin, Z. Wang et al., "A transferable satellite-derived bathymetry model without site-specific calibration for Case-1 optically shallow waters using Sentinel-2/MSI imagery," GIScience & Remote Sensing, vol. 63, no. 1, art. 2753271, 2026. doi:10.1080/15481603.2026.2753271. [DOI](https://doi.org/10.1080/15481603.2026.2753271)
- [124] Z. Chen, L. Wang, W. Feng, Y. Gu, J. Li, Y. P. Wang, "Advancing coral reef bathymetry: A GAN-augmented and stratified CNN analysis of fused ICESat-2 and Sentinel-2 dataset," IEEE Transactions on Geoscience and Remote Sensing, vol. 64, pp. 1-11, 2026. doi:10.1109/TGRS.2026.3659873. [DOI](https://doi.org/10.1109/TGRS.2026.3659873)
- [125] J. Ge, P. Qin, T. Lu, Z. Lin, S. Xing, R. Kong, "Combinatorial selection of multi-pass ICESat-2 ATL24 calibration tracks for Sentinel-2 satellite-derived bathymetry," Remote Sensing, vol. 18, no. 22, art. 3866, 2026. doi:10.3390/rs18223866. [DOI](https://doi.org/10.3390/rs18223866)
- [126] J. Wang, G. Zhang, S. Xing, X. Geng, X. Zhang, J. Wang, "Physics-guided residual learning network for satellite-derived bathymetry in heterogeneous coastal waters," Remote Sensing, vol. 18, no. 23, art. 4094, 2026. doi:10.3390/rs18234094. [DOI](https://doi.org/10.3390/rs18234094)
- [128] M. Brezovsky, A. Günthner, F. Schulte, L. Winiwarter, B. Jutzi, G. Mandlburger, "BathyFacto: Refraction-aware two-media neural radiance fields for bathymetry," ISPRS Open Journal of Photogrammetry and Remote Sensing, vol. 22, art. 100158, 2026. doi:10.1016/j.ophoto.2026.100158. [DOI](https://doi.org/10.1016/j.ophoto.2026.100158)
- [129] Z. Wang, S. Nie, C. Wang, J. Zuo, X. Xi, X. Bian, X. Zhu, B. Yang, "A novel bathymetric mapping framework integrating indirect inversion of ICESat-2 and multi-source remote sensing data," Remote Sensing of Environment, vol. 332, art. 115054, 2026. doi:10.1016/j.rse.2025.115054. [DOI](https://doi.org/10.1016/j.rse.2025.115054)
- [133] J. Chen, Z. Wu, F. Yang, M. Wang, K. Zhang, D. Zhao et al., "S2DDM: Single-beam-to-DEM diffusion model for large-scale consistent seabed terrain restoration based on single-beam bathymetric data," GIScience & Remote Sensing, vol. 63, no. 1, art. 2617704, 2026. doi:10.1080/15481603.2026.2617704. [DOI](https://doi.org/10.1080/15481603.2026.2617704)
- [134] P. Agrafiotis, B. Demir, "Seabed-Net: A multi-task network for joint bathymetry estimation and seabed classification from remote sensing imagery in shallow waters," ISPRS Journal of Photogrammetry and Remote Sensing, vol. 231, pp. 414-430, 2026. doi:10.1016/j.isprsjprs.2025.11.007; arXiv:2510.19329. [arXiv](https://arxiv.org/abs/2510.19329) · [DOI](https://doi.org/10.1016/j.isprsjprs.2025.11.007)
- [137] R. Jones, A. Knudby, "Does hyperspectral imagery improve satellite-derived bathymetry? A case study from a Posidonia oceanica-dominated Mediterranean region," Remote Sensing, vol. 18, no. 1, art. 46, 2026 (online December 2025). doi:10.3390/rs18010046. [DOI](https://doi.org/10.3390/rs18010046)
- [142] M. Luo, L. Ye, Y. Ma, S. Chu, L. Cheng, "PhysFormer: A multiscale transformer with semianalytical spectral constraints for deep-water satellite derived bathymetry," IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, vol. 19, pp. 15377-15391, 2026. doi:10.1109/JSTARS.2026.3686271. [DOI](https://doi.org/10.1109/JSTARS.2026.3686271)
- [143] Y. Pang, Y. Xue, Y. Zhang, Z. Ma, X. Xing, M. Xu, X. Fu, C. Hu, "Large-scale bathymetry in high-turbidity rivers enabled by remote sensing and artificial intelligence," Environmental Science and Ecotechnology, vol. 32, art. 100711, 2026. doi:10.1016/j.ese.2026.100711. [DOI](https://doi.org/10.1016/j.ese.2026.100711)
- [144] B. Cao, B. Cao, Y. Xu, H. Liu, H. Gong, Y. Tang, "Rational utilization of multitemporal satellite remote sensing data for fully satellite-derived bathymetry," IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, vol. 19, pp. 33986-34005, 2026. doi:10.1109/JSTARS.2026.3738138. [DOI](https://doi.org/10.1109/JSTARS.2026.3738138)
- [145] T. Dias, P. Carvalho, A. C. Costa, M. L. Baptista, "Improving UAV-derived nearshore bathymetry using geospatial machine learning," IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, vol. 19, pp. 28077-28093, 2026. doi:10.1109/JSTARS.2026.3721930. [DOI](https://doi.org/10.1109/JSTARS.2026.3721930)
- [146] J. Hao, J. Li, Y. Zhang, J. Hu, Q. Tang, "SSFE-PFE-DGCNN: A segmented statistical filtering enhanced physics-feature dynamic graph convolutional network for ICESat-2 photon cloud denoising," IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, vol. 19, pp. 31179-31197, 2026. doi:10.1109/JSTARS.2026.3724885. [DOI](https://doi.org/10.1109/JSTARS.2026.3724885)
- [148] R. Yang, J. Wu, "Reconstructing inland lake bathymetry in optically complex waters by fusing ICESat-2 altimetry and Sentinel-2 imagery: A case study of Lake Balkhash," Journal of Hydrology: Regional Studies, vol. 66, art. 103703, 2026. doi:10.1016/j.ejrh.2026.103703. [DOI](https://doi.org/10.1016/j.ejrh.2026.103703)
- [153] S. Frugier, R. Almar, E. W. J. Bergsma, S. A. Bak, "Standalone color-based bathymetry over 10 years at Duck (NC, USA) from optical satellite imagery and wave breaking analysis," Coastal Engineering, vol. 203, art. 104855, 2026. doi:10.1016/j.coastaleng.2025.104855. [DOI](https://doi.org/10.1016/j.coastaleng.2025.104855)
- [159] R. Chénier, G. George, L. Abado, K. Omari, "Satellite-derived bathymetry and the CHS iterative process: Operational challenges with accuracy assessment," The International Hydrographic Review, vol. 32, no. 1, pp. 41-55, 2026. doi:10.58440/ihr-32-1-a02. [DOI](https://doi.org/10.58440/ihr-32-1-a02)
- [161] NOAA Office for Coastal Management, "Coastal Topobathy Lidar," Digital Coast data collection (topobathymetric lidar from USACE JALBTCX, NOAA and USGS, 1999 to present), https://coast.noaa.gov/digitalcoast/data/jalbtcx.html, accessed December 2026.

### 2025

- [66] C. E. Parrish, L. A. Magruder, J. Perry, M. Holwill, J. P. Swinski, K. Kief, "Analysis and accuracy assessment of a new global nearshore ICESat-2 bathymetric data product," Earth and Space Science, vol. 12, no. 8, art. e2025EA004391, 2025. doi:10.1029/2025EA004391. [DOI](https://doi.org/10.1029/2025EA004391)
- [73] J. He, S. Zhang, W. Feng, X. Cui, M. Zhong, "A sliding window-based coastal bathymetric method for ICESat-2 photon-counting LiDAR data with variable photon density," Remote Sensing of Environment, vol. 318, art. 114614, 2025. doi:10.1016/j.rse.2025.114614. [DOI](https://doi.org/10.1016/j.rse.2025.114614)
- [74] Z. Shi, J. Li, Z. Yang, H. Long, H. Cui, S. Zhao, X. Li, Q. Li, "A linear feature-based method for signal photon extraction and bathymetric retrieval using ICESat-2 data," Remote Sensing, vol. 17, no. 16, art. 2792, 2025. doi:10.3390/rs17162792. [DOI](https://doi.org/10.3390/rs17162792)
- [78] Y. Cui, S. Wang, Y. Yu, G. Liu, W. Ma, Y. Huang, T. Yang, X. Yang, "Shallow-water bathymetry mapping from satellite SAR imagery using deep learning with multiple feature inputs," Chinese Journal of Space Science, vol. 45, no. 2, pp. 424-436, 2025 (in Chinese, with English abstract). doi:10.11728/cjss2025.02.2024-0158. [DOI](https://doi.org/10.11728/cjss2025.02.2024-0158)
- [81] A. N. Klotz, P. Gurruchaga, R. Almar, A. M. Z. Lange, E. W. J. Bergsma, "Deriving nearshore bathymetry and waves characteristics from a single UAV video," Coastal Engineering, vol. 202, art. 104820, 2025. doi:10.1016/j.coastaleng.2025.104820. [DOI](https://doi.org/10.1016/j.coastaleng.2025.104820)
- [87] A. Song, "TAGNet: A tidal flat-attentive graph network designed for airborne bathymetric LiDAR point cloud classification," ISPRS International Journal of Geo-Information, vol. 14, no. 12, art. 466, 2025. doi:10.3390/ijgi14120466. [DOI](https://doi.org/10.3390/ijgi14120466)
- [89] P. Agrafiotis, B. Demir, "Deep learning-based bathymetry retrieval without in-situ depths using remote sensing imagery and SfM-MVS DSMs with data gaps," ISPRS Journal of Photogrammetry and Remote Sensing, vol. 225, pp. 341-361, 2025. doi:10.1016/j.isprsjprs.2025.04.020. [DOI](https://doi.org/10.1016/j.isprsjprs.2025.04.020)
- [91] C. G. E. Anagnostopoulos, V. Papaioannou, K. Vlachos, A. Moumtzidou, I. Gialampoukidis, S. Vrochidis, I. Kompatsiaris, "Sentinel-2 satellite-derived bathymetry with data-efficient domain adaptation," Journal of Marine Science and Engineering, vol. 13, no. 7, art. 1374, 2025. doi:10.3390/jmse13071374. [DOI](https://doi.org/10.3390/jmse13071374)
- [92] C. Liu, H. Xie, K. Luan, Q. Xu, Y. Sun, M. Ji, X. Tong, "Generalized satellite-derived bathymetry across spatial and temporal domains: A domain-adaptive deep learning approach with multi-source remote sensing data," ISPRS Journal of Photogrammetry and Remote Sensing, vol. 230, pp. 452-468, 2025. doi:10.1016/j.isprsjprs.2025.09.021. [DOI](https://doi.org/10.1016/j.isprsjprs.2025.09.021)
- [93] S. Qian, Y. Chen, W. Wang, G. Zhang, L. Li, Z. Hao, Y. Wang, "Physics-guided deep neural networks for bathymetric mapping using Sentinel-2 multi-spectral imagery," Frontiers in Marine Science, vol. 12, art. 1636124, 2025. doi:10.3389/fmars.2025.1636124. [DOI](https://doi.org/10.3389/fmars.2025.1636124)
- [95] J. Jung, C. E. Parrish, L. A. Magruder, J. Herrmann, S. Yoo, J. S. Perry, "ICESat-2 bathymetry algorithms: A review of the current state-of-the-art and future outlook," ISPRS Journal of Photogrammetry and Remote Sensing, vol. 223, pp. 413-439, 2025. doi:10.1016/j.isprsjprs.2025.03.016. [DOI](https://doi.org/10.1016/j.isprsjprs.2025.03.016)
- [96] P. Kujawa, F. Remondino, "A review of image- and LiDAR-based mapping of shallow water scenarios," Remote Sensing, vol. 17, no. 12, art. 2086, 2025. doi:10.3390/rs17122086. [DOI](https://doi.org/10.3390/rs17122086)
- [97] A. Kalybekova, "A review of advancements and applications of satellite-derived bathymetry," Engineered Science, vol. 35, art. 1541, 2025. doi:10.30919/es1541. [DOI](https://doi.org/10.30919/es1541)
- [102] L. A. Magruder, C. E. Parrish, J. Perry, M. Holwill, J. P. Swinski, K. Kief, "ICESat-2 coastal and nearshore bathymetry product algorithm development," Earth and Space Science, vol. 12, no. 10, art. e2025EA004390, 2025. doi:10.1029/2025EA004390. [DOI](https://doi.org/10.1029/2025EA004390)
- [114] K. K. W. Tang, M. H. M. Yatim, N. Darwin, W. A. W. Aris, S. C. Yen, N. M. Fadil, "Seamless multisource topo-bathymetric elevation modelling for river basins: A review of UAV and USV integration techniques," Revue Internationale de Géomatique, vol. 34, no. 1, pp. 587-602, 2025. doi:10.32604/rig.2025.065583. [DOI](https://doi.org/10.32604/rig.2025.065583)
- [123] L. Ye, H. Chen, J. Xiao, C. Lu, J. Zhang, S. Chu et al., "PHY-SDB: A dual-physics-guided deep learning framework for hyperspectral satellite-derived bathymetry," GIScience & Remote Sensing, vol. 62, no. 1, art. 2594809, 2025. doi:10.1080/15481603.2025.2594809. [DOI](https://doi.org/10.1080/15481603.2025.2594809)
- [140] W. Zhu, Y. Huang, T. Cao, X. Zhang, Q. Xie, K. Luan et al., "Satellite-derived bathymetry combined with Sentinel-2 and ICESat-2 datasets using deep learning," IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, vol. 18, pp. 18376-18390, 2025. doi:10.1109/JSTARS.2025.3589289. [DOI](https://doi.org/10.1109/JSTARS.2025.3589289)
- [141] X. Zhang, M. R. Al Shehhi, "Bathymetry estimation for coastal regions using self-attention," Scientific Reports, vol. 15, art. 970, 2025. doi:10.1038/s41598-024-83705-9. [DOI](https://doi.org/10.1038/s41598-024-83705-9)
- [151] R. Almar, E. W. J. Bergsma, G. Thoumyre, A. Giros, P. Marchesiello, S. Lemai-Chenevier et al., "Global 1-km coastal bathymetry from Sentinel-2 wave inversion using the Satellite-to-Shores (S2Shores) toolbox," Scientific Data, vol. 12, art. 1941, 2025. doi:10.1038/s41597-025-06402-w. [DOI](https://doi.org/10.1038/s41597-025-06402-w)
- [152] A. O'Dea, D. L. Anderson, R. A. Holman, C. Painter, K. L. Brodie, "Wave kinematics-based bathymetry estimates from satellite optical video," Coastal Engineering, vol. 200, art. 104753, 2025. doi:10.1016/j.coastaleng.2025.104753. [DOI](https://doi.org/10.1016/j.coastaleng.2025.104753)
- [160] S. Christofilakos, A. P. Pertiwi, A. Cárdenas Reyes, S. Carpenter, N. Thomas, D. Traganos, P. H. Reinartz, "A cloud-based framework for the quantification of the uncertainty of a machine learning produced satellite-derived bathymetry," Remote Sensing, vol. 17, no. 17, art. 3060, 2025. doi:10.3390/rs17173060. [DOI](https://doi.org/10.3390/rs17173060)

### 2024

- [23] P. Agrafiotis, Ł. Janowski, D. Skarlatos, B. Demir, "MagicBathyNet: A multimodal remote sensing dataset for bathymetry prediction and pixel-based classification in shallow waters," in Proc. IEEE IGARSS 2024, Athens, pp. 249-253, 2024. doi:10.1109/IGARSS53475.2024.10641355; arXiv:2405.15477. [arXiv](https://arxiv.org/abs/2405.15477) · [DOI](https://doi.org/10.1109/IGARSS53475.2024.10641355)
- [49] International Hydrographic Organization, Guidance to Satellite-Derived Bathymetry, Publication B-13, Edition 1.0.0, Monaco, March 2024.
- [68] W. Qin, Y. Song, Y. Zou, H. Zhu, H. Guan, "A novel ICESat-2 signal photon extraction method based on convolutional neural network," Remote Sensing, vol. 16, no. 1, art. 203, 2024. doi:10.3390/rs16010203. [DOI](https://doi.org/10.3390/rs16010203)
- [76] S. D. Mudiyanselage, B. Wilkinson, A. Abd-Elrahman, "Automated high-resolution bathymetry from Sentinel-1 SAR images in deeper nearshore coastal waters in Eastern Florida," Remote Sensing, vol. 16, no. 1, art. 1, 2024. doi:10.3390/rs16010001. [DOI](https://doi.org/10.3390/rs16010001)
- [84] J. P. Coffelt, A. Smith, N. Conen, P. Kampmann, "Segmentation of multibeam echosounder bathymetry and backscatter," in Proc. OCEANS 2024 - Singapore, pp. 1-6, 2024. doi:10.1109/OCEANS51537.2024.10706267. [DOI](https://doi.org/10.1109/OCEANS51537.2024.10706267)
- [85] N. Irisawa, M. Iiyama, "High-resolution bathymetry by deep-learning based point cloud upsampling," IEEE Access, vol. 12, pp. 4387-4398, 2024. doi:10.1109/ACCESS.2023.3349149. [DOI](https://doi.org/10.1109/ACCESS.2023.3349149)
- [106] J. He, S. Zhang, X. Cui, W. Feng, "Remote sensing for shallow bathymetry: A systematic review," Earth-Science Reviews, vol. 258, art. 104957, 2024. doi:10.1016/j.earscirev.2024.104957. [DOI](https://doi.org/10.1016/j.earscirev.2024.104957)
- [113] C. Frizzle, M. Trudel, S. Daniel, A. Pruneau, J. Noman, "LiDAR topo-bathymetry for riverbed elevation assessment: A review of approaches and performance for hydrodynamic modelling of flood plains," Earth Surface Processes and Landforms, vol. 49, no. 9, pp. 2585-2600, 2024. doi:10.1002/esp.5808. [DOI](https://doi.org/10.1002/esp.5808)
- [118] Z. Hao, F. Chen, X. Jia, X. Cai, C. Yang, Y. Du, F. Ling, "GRDL: A new global reservoir area-storage-depth data set derived through deep learning-based bathymetry reconstruction," Water Resources Research, vol. 60, no. 1, art. e2023WR035781, 2024. doi:10.1029/2023WR035781. [DOI](https://doi.org/10.1029/2023WR035781)
- [119] X. Liu, Y. Song, C. Shen, "Bathymetry inversion using a deep-learning-based surrogate for shallow water equations solvers," Water Resources Research, vol. 60, no. 3, art. e2023WR035890, 2024. doi:10.1029/2023WR035890. [DOI](https://doi.org/10.1029/2023WR035890)
- [122] C. Xie, P. Chen, S. Zhang, H. Huang, "Nearshore bathymetry from ICESat-2 LiDAR and Sentinel-2 imagery datasets using physics-informed CNN," Remote Sensing, vol. 16, no. 3, art. 511, 2024. doi:10.3390/rs16030511. [DOI](https://doi.org/10.3390/rs16030511)
- [132] R. Agrawal, K. Nambiar, B. Chhaglani, M. Chitre, P. B. Sujit, "OAS-GPUCB: On-the-way adaptive sampling using GPUCB for bathymetry mapping," in Proc. IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), pp. 1265-1270, 2024. doi:10.1109/IROS58592.2024.10801947. [DOI](https://doi.org/10.1109/IROS58592.2024.10801947)
- [135] F. Corcoran, C. E. Parrish, L. A. Magruder, J. P. Swinski, "A scalable, cloud-based workflow for spectrally-attributed ICESat-2 bathymetry with application to benthic habitat mapping using deep learning," Earth and Space Science, vol. 11, no. 11, art. e2024EA003735, 2024. doi:10.1029/2024EA003735. [DOI](https://doi.org/10.1029/2024EA003735)
- [138] Z. Wu, Y. Zhao, S. Wu, H. Chen, C. Song, Z. Mao, W. Shen, "Satellite-derived bathymetry using a fast feature cascade learning model in turbid coastal waters," Journal of Remote Sensing, vol. 4, art. 0272, 2024. doi:10.34133/remotesensing.0272. [DOI](https://doi.org/10.34133/remotesensing.0272)
- [139] X. Qin, Z. Wu, X. Luo, J. Shang, D. Zhao, J. Zhou et al., "MuSRFM: Multiple scale resolution fusion based precise and robust satellite derived bathymetry model for island nearshore shallow water regions using Sentinel-2 multi-spectral imagery," ISPRS Journal of Photogrammetry and Remote Sensing, vol. 218, pp. 150-169, 2024. doi:10.1016/j.isprsjprs.2024.09.007. [DOI](https://doi.org/10.1016/j.isprsjprs.2024.09.007)
- [147] X. Han, G. Zhang, J. Wang, K.-H. Tseng, J. Li, R. I. Woolway, C. K. Shum, F. Xu, "Reconstructing Tibetan Plateau lake bathymetry using ICESat-2 photon-counting laser altimetry," Remote Sensing of Environment, vol. 315, art. 114458, 2024. doi:10.1016/j.rse.2024.114458. [DOI](https://doi.org/10.1016/j.rse.2024.114458)
- [149] J. T. Dietrich, A. R. Reese, A. Gibbons, L. A. Magruder, C. E. Parrish, "Analysis of ICESat-2 data acquisition algorithm parameter enhancements to improve worldwide bathymetric coverage," Earth and Space Science, vol. 11, no. 2, art. e2023EA003270, 2024. doi:10.1029/2023EA003270. [DOI](https://doi.org/10.1029/2023EA003270)
- [150] R. Almar, E. W. J. Bergsma, G. Thoumyre, S. Lemai-Chenevier, S. Loyer, S. Artigues et al., "Satellite-derived bathymetry from correlation of Sentinel-2 spectral bands to derive wave kinematics: Qualification of Sentinel-2 S2Shores estimates with hydrographic standards," Coastal Engineering, vol. 189, art. 104458, 2024. doi:10.1016/j.coastaleng.2024.104458. [DOI](https://doi.org/10.1016/j.coastaleng.2024.104458)
- [156] K. Luan, X. Zhao, W. Kong, T. Chen, H. Xie, X. Liu, F. Wang, "A novel ray tracing approach for bathymetry using UAV-based dual-polarization photon-counting LiDAR," IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, vol. 17, pp. 20284-20303, 2024. doi:10.1109/JSTARS.2024.3487584. [DOI](https://doi.org/10.1109/JSTARS.2024.3487584)
- [158] J. Meng, J. Yan, Q. Zhang, "Anti-interference bottom detection method of multibeam echosounders based on deep learning models," Remote Sensing, vol. 16, no. 3, art. 530, 2024. doi:10.3390/rs16030530. [DOI](https://doi.org/10.3390/rs16030530)

### 2023

- [20] M. Al Najar, G. Thoumyre, E. W. J. Bergsma, R. Almar, R. Benshila, D. G. Wilson, "Satellite derived bathymetry using deep learning," Machine Learning, vol. 112, no. 4, pp. 1107-1130, 2023 (online 2021). doi:10.1007/s10994-021-05977-w. [DOI](https://doi.org/10.1007/s10994-021-05977-w)
- [43] J. Jakubik et al., "Foundation models for generalist geospatial artificial intelligence," arXiv:2310.18660, 2023. [arXiv](https://arxiv.org/abs/2310.18660)
- [65] M. L. Troup, M. Hatcher, D. Barclay, "Creating an autonomous hovercraft for bathymetric surveying in extremely shallow water (<1 m)," Sensors, vol. 23, no. 17, art. 7375, 2023. doi:10.3390/s23177375. [DOI](https://doi.org/10.3390/s23177375)
- [67] Y. Lin, A. J. Knudby, "Global automated extraction of bathymetric photons from ICESat-2 data based on a PointNet++ model," International Journal of Applied Earth Observation and Geoinformation, vol. 124, art. 103512, 2023. doi:10.1016/j.jag.2023.103512. [DOI](https://doi.org/10.1016/j.jag.2023.103512)
- [69] Z. Leng, J. Zhang, Y. Ma, J. Zhang, "ICESat-2 bathymetric signal reconstruction method based on a deep learning model with active-passive data fusion," Remote Sensing, vol. 15, no. 2, art. 460, 2023. doi:10.3390/rs15020460. [DOI](https://doi.org/10.3390/rs15020460)
- [70] F. Corcoran, C. E. Parrish, "DORSL-FIN: A self-supervised neural network for recovering missing bathymetry from ICESat-2," Photogrammetric Engineering and Remote Sensing, vol. 89, no. 9, pp. 561-575, 2023. doi:10.14358/PERS.23-00011R2. [DOI](https://doi.org/10.14358/PERS.23-00011R2)
- [75] J. Yang, Y. Ma, H. Zheng, Y. Gu, H. Zhou, S. Li, "Analysis and correction of water forward-scattering-induced bathymetric bias for spaceborne photon-counting LiDAR," Remote Sensing, vol. 15, no. 4, art. 931, 2023. doi:10.3390/rs15040931. [DOI](https://doi.org/10.3390/rs15040931)
- [82] J. Long, H. Zhang, J. Zhao, "A comprehensive deep learning-based outlier removal method for multibeam bathymetric point cloud," IEEE Transactions on Geoscience and Remote Sensing, vol. 61, pp. 1-22, 2023. doi:10.1109/TGRS.2023.3242095. [DOI](https://doi.org/10.1109/TGRS.2023.3242095)
- [88] D. Mader, K. Richter, P. Westfeld, H.-G. Maas, "Volumetric nonlinear ortho full-waveform stacking in airborne LiDAR bathymetry for reliable water bottom point detection in shallow waters," ISPRS Journal of Photogrammetry and Remote Sensing, vol. 204, pp. 145-162, 2023. doi:10.1016/j.isprsjprs.2023.08.014. [DOI](https://doi.org/10.1016/j.isprsjprs.2023.08.014)
- [99] Y. Xie, N. Bore, J. Folkesson, "Neural network normal estimation and bathymetry reconstruction from sidescan sonar," IEEE Journal of Oceanic Engineering, vol. 48, no. 1, pp. 218-232, 2023. doi:10.1109/JOE.2022.3194899; arXiv:2206.07819. [arXiv](https://arxiv.org/abs/2206.07819) · [DOI](https://doi.org/10.1109/JOE.2022.3194899)
- [110] T. Duplančić Leder, M. Baučić, N. Leder, F. Gilić, "Optical satellite-derived bathymetry: An overview and WoS and Scopus bibliometric analysis," Remote Sensing, vol. 15, no. 5, art. 1294, 2023. doi:10.3390/rs15051294. [DOI](https://doi.org/10.3390/rs15051294)
- [111] J. Laporte, H. Dolou, J. Avis, O. Arino, "Thirty years of satellite derived bathymetry: The charting tool that hydrographers can no longer ignore," The International Hydrographic Review, vol. 29, no. 1, pp. 170-184, 2023 (reprint of a paper first published in 2020). doi:10.58440/ihr-29-a20. [DOI](https://doi.org/10.58440/ihr-29-a20)
- [112] Z. Li, Z. Peng, Z. Zhang, Y. Chu, C. Xu, S. Yao et al., "Exploring modern bathymetry: A comprehensive review of data acquisition devices, model accuracy, and interpolation techniques for enhanced underwater mapping," Frontiers in Marine Science, vol. 10, art. 1178845, 2023. doi:10.3389/fmars.2023.1178845. [DOI](https://doi.org/10.3389/fmars.2023.1178845)
- [115] M. Guillaume, A. Minghelli, M. Chami, M. Lei, "Determination of Bayesian Cramér-Rao bounds for estimating uncertainties in the bio-optical properties of the water column, the seabed depth and composition in a coastal environment," Remote Sensing, vol. 15, no. 9, art. 2242, 2023. doi:10.3390/rs15092242. [DOI](https://doi.org/10.3390/rs15092242)
- [117] K. T. Martinsen, K. Sand-Jensen, R. Selvan, "Predicting lake bathymetry from the topography of the surrounding terrain using deep learning," Limnology and Oceanography: Methods, vol. 21, no. 10, pp. 625-636, 2023. doi:10.1002/lom3.10573. [DOI](https://doi.org/10.1002/lom3.10573)
- [131] Q. Chen, N. Wang, Z. Chen, "Simultaneous mapping of nearshore bathymetry and waves based on physics-informed deep learning," Coastal Engineering, vol. 183, art. 104337, 2023. doi:10.1016/j.coastaleng.2023.104337. [DOI](https://doi.org/10.1016/j.coastaleng.2023.104337)
- [136] I. Caballero, R. P. Stumpf, "Confronting turbidity, the major challenge for satellite-derived coastal bathymetry," Science of the Total Environment, vol. 870, art. 161898, 2023. doi:10.1016/j.scitotenv.2023.161898. [DOI](https://doi.org/10.1016/j.scitotenv.2023.161898)
- [155] H. S. Løvås, O. K. Hasler, D. D. Langer, A. J. Sørensen, "Coregistration of hyperspectral imagery with photogrammetry for shallow-water mapping," IEEE Transactions on Geoscience and Remote Sensing, vol. 61, pp. 1-24, 2023. doi:10.1109/TGRS.2023.3262968. [DOI](https://doi.org/10.1109/TGRS.2023.3262968)
- [157] L.-F. Constantinoiu, M. Bernardino, E. V. C. Rusu, "Autonomous shallow water hydrographic survey using a proto-type USV," Journal of Marine Science and Engineering, vol. 11, no. 4, art. 799, 2023. doi:10.3390/jmse11040799. [DOI](https://doi.org/10.3390/jmse11040799)

### 2022

- [22] B. Wilson, A. Singh, A. Sethi, "Shallow water bathymetry survey using an autonomous surface vehicle," in Proc. IEEE IGARSS 2022, pp. 7898-7901, 2022. doi:10.1109/IGARSS46834.2022.9884007; arXiv:2207.08492. [arXiv](https://arxiv.org/abs/2207.08492) · [DOI](https://doi.org/10.1109/IGARSS46834.2022.9884007)
- [34] Y. Lumban-Gaol, K. A. Ohori, R. Peters, "Extracting coastal water depths from multi-temporal Sentinel-2 images using convolutional neural networks," Marine Geodesy, vol. 45, no. 6, pp. 615-644, 2022. doi:10.1080/01490419.2022.2091696. [DOI](https://doi.org/10.1080/01490419.2022.2091696)
- [44] Y. Cong et al., "SatMAE: Pre-training transformers for temporal and multi-spectral satellite imagery," in Advances in Neural Information Processing Systems 35 (NeurIPS), 2022. doi:10.52202/068431-0015. [DOI](https://doi.org/10.52202/068431-0015)
- [54] G. Mandlburger, "A review of active and passive optical methods in hydrography," The International Hydrographic Review, vol. 28, pp. 8-52, 2022. doi:10.58440/ihr-28-a15. [DOI](https://doi.org/10.58440/ihr-28-a15)
- [72] J. Zhong, J. Sun, Z. Lai, Y. Song, "Nearshore bathymetry from ICESat-2 LiDAR and Sentinel-2 imagery datasets using deep learning approach," Remote Sensing, vol. 14, no. 17, art. 4229, 2022. doi:10.3390/rs14174229. [DOI](https://doi.org/10.3390/rs14174229)
- [79] M. Al Najar, R. Benshila, Y. El Bennioui, G. Thoumyre, R. Almar, E. W. J. Bergsma, J.-M. Delvit, D. G. Wilson, "Coastal bathymetry estimation from Sentinel-2 satellite imagery: Comparing deep learning and physics-based approaches," Remote Sensing, vol. 14, no. 5, art. 1196, 2022. doi:10.3390/rs14051196. [DOI](https://doi.org/10.3390/rs14051196)
- [127] J. He, J. Lin, X. Liao, "Fully-covered bathymetry of clear tufa lakes using UAV-acquired overlapping images and neural networks," Journal of Hydrology, vol. 615, art. 128666, 2022. doi:10.1016/j.jhydrol.2022.128666. [DOI](https://doi.org/10.1016/j.jhydrol.2022.128666)
- [154] M. Al Najar, Y. El Bennioui, G. Thoumyre, R. Almar, E. W. J. Bergsma, R. Benshila, J.-M. Delvit, D. G. Wilson, "A combined color and wave-based approach to satellite derived bathymetry using deep learning," The International Archives of the Photogrammetry, Remote Sensing and Spatial Information Sciences, vol. XLIII-B3-2022, pp. 9-16, 2022. doi:10.5194/isprs-archives-XLIII-B3-2022-9-2022. [DOI](https://doi.org/10.5194/isprs-archives-XLIII-B3-2022-9-2022)
- [163] J. Herrmann, L. A. Magruder, J. Markel, C. E. Parrish, "Assessing the ability to quantify bathymetric change over time using solely satellite-based measurements," Remote Sensing, vol. 14, no. 5, art. 1232, 2022. doi:10.3390/rs14051232. [DOI](https://doi.org/10.3390/rs14051232)

### 2021

- [3] M. Ashphaq, P. K. Srivastava, D. Mitra, "Review of near-shore satellite derived bathymetry: Classification and account of five decades of coastal bathymetry research," Journal of Ocean Engineering and Science, vol. 6, no. 4, pp. 340-359, 2021. doi:10.1016/j.joes.2021.02.006. [DOI](https://doi.org/10.1016/j.joes.2021.02.006)
- [16] N. Thomas, A. P. Pertiwi, D. Traganos, D. Lagomasino, D. Poursanidis, S. Moreno, L. Fatoyinbo, "Space-borne cloud-native satellite-derived bathymetry (SDB) models using ICESat-2 and Sentinel-2," Geophysical Research Letters, vol. 48, no. 6, art. e2020GL092170, 2021. doi:10.1029/2020GL092170. [DOI](https://doi.org/10.1029/2020GL092170)
- [26] G. Mandlburger, M. Kölle, H. Nübel, U. Soergel, "BathyNet: A deep neural network for water depth mapping from multispectral aerial images," PFG Journal of Photogrammetry, Remote Sensing and Geoinformation Science, vol. 89, no. 2, pp. 71-89, 2021. doi:10.1007/s41064-021-00142-3. [DOI](https://doi.org/10.1007/s41064-021-00142-3)
- [57] B. A. Babbel, C. E. Parrish, L. A. Magruder, "ICESat-2 elevation retrievals in support of satellite-derived bathymetry for global science applications," Geophysical Research Letters, vol. 48, no. 5, art. e2020GL090629, 2021. doi:10.1029/2020GL090629. [DOI](https://doi.org/10.1029/2020GL090629)
- [58] A. Albright, C. Glennie, "Nearshore bathymetry from fusion of Sentinel-2 and ICESat-2 observations," IEEE Geoscience and Remote Sensing Letters, vol. 18, no. 5, pp. 900-904, 2021. doi:10.1109/LGRS.2020.2987778. [DOI](https://doi.org/10.1109/LGRS.2020.2987778)
- [61] H.-J. Hsu, C.-Y. Huang, M. Jasinski, Y. Li, H. Gao, T. Yamanokuchi, C.-G. Wang, T.-M. Chang, H. Ren, C.-Y. Kuo, K.-H. Tseng, "A semi-empirical scheme for bathymetric mapping in shallow water by ICESat-2 and Sentinel-2: A case study in the South China Sea," ISPRS Journal of Photogrammetry and Remote Sensing, vol. 178, pp. 1-19, 2021. doi:10.1016/j.isprsjprs.2021.05.012. [DOI](https://doi.org/10.1016/j.isprsjprs.2021.05.012)
- [63] Z. Liu et al., "Swin Transformer: Hierarchical vision transformer using shifted windows," in Proc. IEEE/CVF ICCV, pp. 9992-10002, 2021. doi:10.1109/ICCV48922.2021.00986. [DOI](https://doi.org/10.1109/ICCV48922.2021.00986)
- [80] R. Almar, E. W. J. Bergsma, G. Thoumyre, M. W. Baba, G. Cesbron, C. Daly, T. Garlan, A. Lifermann, "Global satellite-based coastal bathymetry from waves," Remote Sensing, vol. 13, no. 22, art. 4628, 2021. doi:10.3390/rs13224628. [DOI](https://doi.org/10.3390/rs13224628)
- [100] J. Li, D. E. Knapp, M. Lyons, C. Roelfsema, S. Phinn, S. R. Schill, G. P. Asner, "Automated global shallow water bathymetry mapping using Google Earth Engine," Remote Sensing, vol. 13, no. 8, art. 1469, 2021. doi:10.3390/rs13081469. [DOI](https://doi.org/10.3390/rs13081469)
- [105] G. Cesbron, A. Melet, R. Almar, A. Lifermann, D. Tullot, L. Crosnier, "Pan-European satellite-derived coastal bathymetry: Review, user needs and future services," Frontiers in Marine Science, vol. 8, art. 740830, 2021. doi:10.3389/fmars.2021.740830. [DOI](https://doi.org/10.3389/fmars.2021.740830)
- [116] W. Xu, K. Guo, Y. Liu, Z. Tian, Q. Tang, Z. Dong, J. Li, "Refraction error correction of airborne LiDAR bathymetry data considering sea surface waves," International Journal of Applied Earth Observation and Geoinformation, vol. 102, art. 102402, 2021. doi:10.1016/j.jag.2021.102402. [DOI](https://doi.org/10.1016/j.jag.2021.102402)
- [130] A. M. Collins, M. P. Geheran, T. J. Hesser, A. S. Bak, K. L. Brodie, M. W. Farthing, "Development of a fully convolutional neural network to derive surf-zone bathymetry from close-range imagery of waves in Duck, NC," Remote Sensing, vol. 13, no. 23, art. 4907, 2021. doi:10.3390/rs13234907. [DOI](https://doi.org/10.3390/rs13234907)
- [162] I. Caballero, R. P. Stumpf, "On the use of Sentinel-2 satellites and lidar surveys for the change detection of shallow bathymetry: The case study of North Carolina inlets," Coastal Engineering, vol. 169, art. 103936, 2021. doi:10.1016/j.coastaleng.2021.103936. [DOI](https://doi.org/10.1016/j.coastaleng.2021.103936)

### 2020

- [2] T. Kutser, J. Hedley, C. Giardino, C. Roelfsema, V. E. Brando, "Remote sensing of shallow waters: A 50 year retrospective and future directions," Remote Sensing of Environment, vol. 240, art. 111619, 2020. doi:10.1016/j.rse.2019.111619. [DOI](https://doi.org/10.1016/j.rse.2019.111619)
- [6] International Hydrographic Organization, IHO Standards for Hydrographic Surveys, Publication S-44, Edition 6.0.0, Monaco, September 2020 (current edition 6.2.0, October 2024).
- [15] Y. Ma, N. Xu, Z. Liu, B. Yang, F. Yang, X. H. Wang, S. Li, "Satellite-derived bathymetry using the ICESat-2 lidar and Sentinel-2 imagery datasets," Remote Sensing of Environment, vol. 250, art. 112047, 2020. doi:10.1016/j.rse.2020.112047. [DOI](https://doi.org/10.1016/j.rse.2020.112047)
- [21] B. Wilson, N. C. Kurian, A. Singh, A. Sethi, "Satellite-derived bathymetry using deep convolutional neural network," in Proc. IEEE IGARSS 2020, pp. 2280-2283, 2020. doi:10.1109/IGARSS39084.2020.9324053. [DOI](https://doi.org/10.1109/IGARSS39084.2020.9324053)
- [32] B. Ai et al., "Convolutional neural network to retrieve water depth in marine shallow water area from remote sensing images," IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, vol. 13, pp. 2888-2898, 2020. doi:10.1109/JSTARS.2020.2993731. [DOI](https://doi.org/10.1109/JSTARS.2020.2993731)
- [38] J. Le Deunf, N. Debese, T. Schmitt, R. Billot, "A review of data cleaning approaches in a hydrographic framework with a focus on bathymetric multibeam echosounder datasets," Geosciences, vol. 10, no. 7, art. 254, 2020. doi:10.3390/geosciences10070254. [DOI](https://doi.org/10.3390/geosciences10070254)

### 2019

- [13] T. A. Neumann et al., "The Ice, Cloud, and Land Elevation Satellite-2 mission: A global geolocated photon product derived from the Advanced Topographic Laser Altimeter System," Remote Sensing of Environment, vol. 233, art. 111325, 2019. doi:10.1016/j.rse.2019.111325. [DOI](https://doi.org/10.1016/j.rse.2019.111325)
- [14] C. E. Parrish, L. A. Magruder, A. L. Neuenschwander, N. Forfinski-Sarkozi, M. Alonzo, M. Jasinski, "Validation of ICESat-2 ATLAS bathymetry and analysis of ATLAS's bathymetric mapping performance," Remote Sensing, vol. 11, no. 14, art. 1634, 2019. doi:10.3390/rs11141634. [DOI](https://doi.org/10.3390/rs11141634)
- [19] E. W. J. Bergsma, R. Almar, P. Maisongrande, "Radon-augmented Sentinel-2 satellite imagery to derive wave-patterns and regional bathymetry," Remote Sensing, vol. 11, no. 16, art. 1918, 2019. doi:10.3390/rs11161918. [DOI](https://doi.org/10.3390/rs11161918)
- [27] P. Agrafiotis, D. Skarlatos, A. Georgopoulos, K. Karantzalos, "DepthLearn: Learning to correct the refraction on point clouds derived from aerial imagery for accurate dense shallow water bathymetry based on SVMs-fusion with LiDAR point clouds," Remote Sensing, vol. 11, no. 19, art. 2225, 2019. doi:10.3390/rs11192225. [DOI](https://doi.org/10.3390/rs11192225)
- [30] G. Mandlburger, "Through-water dense image matching for shallow water bathymetry," Photogrammetric Engineering and Remote Sensing, vol. 85, no. 6, pp. 445-455, 2019. doi:10.14358/PERS.85.6.445. [DOI](https://doi.org/10.14358/PERS.85.6.445)
- [33] T. Sagawa, Y. Yamashita, T. Okumura, T. Yamanokuchi, "Satellite derived bathymetry using machine learning and multi-temporal satellite images," Remote Sensing, vol. 11, no. 10, art. 1155, 2019. doi:10.3390/rs11101155. [DOI](https://doi.org/10.3390/rs11101155)
- [36] I. Caballero, R. P. Stumpf, "Retrieval of nearshore bathymetry from Sentinel-2A and 2B satellites in South Florida coastal waters," Estuarine, Coastal and Shelf Science, vol. 226, art. 106277, 2019. doi:10.1016/j.ecss.2019.106277. [DOI](https://doi.org/10.1016/j.ecss.2019.106277)
- [42] C. Danilo, F. Melgani, "High-coverage satellite-based coastal bathymetry through a fusion of physical and learning methods," Remote Sensing, vol. 11, no. 4, art. 376, 2019. doi:10.3390/rs11040376. [DOI](https://doi.org/10.3390/rs11040376)
- [45] M. Raissi, P. Perdikaris, G. E. Karniadakis, "Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations," Journal of Computational Physics, vol. 378, pp. 686-707, 2019. doi:10.1016/j.jcp.2018.10.045. [DOI](https://doi.org/10.1016/j.jcp.2018.10.045)
- [59] S. Wiehle, A. Pleskachevsky, C. Gebhardt, "Automatic bathymetry retrieval from SAR images," CEAS Space Journal, vol. 11, no. 1, pp. 105-114, 2019. doi:10.1007/s12567-018-0234-4. [DOI](https://doi.org/10.1007/s12567-018-0234-4)

### 2018

- [5] L. Mayer et al., "The Nippon Foundation-GEBCO Seabed 2030 Project: The quest to see the world's oceans completely mapped by 2030," Geosciences, vol. 8, no. 2, art. 63, 2018. doi:10.3390/geosciences8020063. [DOI](https://doi.org/10.3390/geosciences8020063)
- [35] D. Traganos, D. Poursanidis, B. Aggarwal, N. Chrysoulakis, P. Reinartz, "Estimating satellite-derived bathymetry (SDB) with the Google Earth Engine and Sentinel-2," Remote Sensing, vol. 10, no. 6, art. 859, 2018. doi:10.3390/rs10060859. [DOI](https://doi.org/10.3390/rs10060859)
- [47] T. Wilson, S. B. Williams, "Adaptive path planning for depth-constrained bathymetric mapping with an autonomous surface vessel," Journal of Field Robotics, vol. 35, no. 3, pp. 345-358, 2018. doi:10.1002/rob.21718; arXiv:1603.06324. [arXiv](https://arxiv.org/abs/1603.06324) · [DOI](https://doi.org/10.1002/rob.21718)
- [64] M. Hodúl, S. Bird, A. Knudby, R. Chénier, "Satellite derived photogrammetric bathymetry," ISPRS Journal of Photogrammetry and Remote Sensing, vol. 142, pp. 268-277, 2018. doi:10.1016/j.isprsjprs.2018.06.015. [DOI](https://doi.org/10.1016/j.isprsjprs.2018.06.015)

### 2017

- [12] T. Markus et al., "The Ice, Cloud, and land Elevation Satellite-2 (ICESat-2): Science requirements, concept, and implementation," Remote Sensing of Environment, vol. 190, pp. 260-273, 2017. doi:10.1016/j.rse.2016.12.029. [DOI](https://doi.org/10.1016/j.rse.2016.12.029)
- [28] J. T. Dietrich, "Bathymetric structure-from-motion: Extracting shallow stream bathymetry from multi-view stereo photogrammetry," Earth Surface Processes and Landforms, vol. 42, no. 2, pp. 355-364, 2017. doi:10.1002/esp.4060. [DOI](https://doi.org/10.1002/esp.4060)
- [50] B. Lakshminarayanan, A. Pritzel, C. Blundell, "Simple and scalable predictive uncertainty estimation using deep ensembles," in Advances in Neural Information Processing Systems 30 (NeurIPS), 2017. arXiv:1612.01474. [arXiv](https://arxiv.org/abs/1612.01474)
- [51] D. R. Roberts et al., "Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure," Ecography, vol. 40, no. 8, pp. 913-929, 2017. doi:10.1111/ecog.02881. [DOI](https://doi.org/10.1111/ecog.02881)

### 2016

- [53] F. Giordano, G. Mattei, C. Parente, F. Peluso, R. Santamaria, "Integrating sensors into a marine drone for bathymetric 3D surveys in shallow waters," Sensors, vol. 16, no. 1, art. 41, 2016. doi:10.3390/s16010041. [DOI](https://doi.org/10.3390/s16010041)
- [56] Y. Gal, Z. Ghahramani, "Dropout as a Bayesian approximation: Representing model uncertainty in deep learning," in Proc. International Conference on Machine Learning (ICML), pp. 1050-1059, 2016. arXiv:1506.02142. [arXiv](https://arxiv.org/abs/1506.02142)

### 2015

- [29] A. S. Woodget, P. E. Carbonneau, F. Visser, I. P. Maddock, "Quantifying submerged fluvial topography using hyperspatial resolution UAS imagery and structure from motion photogrammetry," Earth Surface Processes and Landforms, vol. 40, no. 1, pp. 47-64, 2015. doi:10.1002/esp.3613. [DOI](https://doi.org/10.1002/esp.3613)
- [62] O. Ronneberger, P. Fischer, T. Brox, "U-Net: Convolutional networks for biomedical image segmentation," in Proc. MICCAI, pp. 234-241, 2015. doi:10.1007/978-3-319-24574-4_28. [DOI](https://doi.org/10.1007/978-3-319-24574-4_28)

### 2014

- [37] S. Pe'eri et al., "Satellite remote sensing as a reconnaissance tool for assessing nautical chart adequacy and completeness," Marine Geodesy, vol. 37, no. 3, pp. 293-314, 2014. doi:10.1080/01490419.2014.902880. [DOI](https://doi.org/10.1080/01490419.2014.902880)

### 2013

- [18] R. Holman, N. Plant, T. Holland, "cBathy: A robust algorithm for estimating nearshore bathymetry," Journal of Geophysical Research: Oceans, vol. 118, no. 5, pp. 2595-2609, 2013. doi:10.1002/jgrc.20199. [DOI](https://doi.org/10.1002/jgrc.20199)

### 2011

- [11] A. G. Dekker et al., "Intercomparison of shallow water bathymetry, hydro-optics, and benthos mapping techniques in Australian and Caribbean coastal environments," Limnology and Oceanography: Methods, vol. 9, no. 9, pp. 396-425, 2011. doi:10.4319/lom.2011.9.396. [DOI](https://doi.org/10.4319/lom.2011.9.396)
- [40] S. Brusch, P. Held, S. Lehner, W. Rosenthal, A. Pleskachevsky, "Underwater bottom topography in coastal areas from TerraSAR-X data," International Journal of Remote Sensing, vol. 32, no. 16, pp. 4527-4543, 2011. doi:10.1080/01431161.2010.489063. [DOI](https://doi.org/10.1080/01431161.2010.489063)
- [41] A. Pleskachevsky, S. Lehner, T. Heege, C. Mott, "Synergy and fusion of optical and synthetic aperture radar satellite data for underwater topography estimation in coastal areas," Ocean Dynamics, vol. 61, no. 12, pp. 2099-2120, 2011. doi:10.1007/s10236-011-0460-1. [DOI](https://doi.org/10.1007/s10236-011-0460-1)

### 2009

- [4] J. Gao, "Bathymetric mapping by means of remote sensing: Methods, accuracy and limitations," Progress in Physical Geography, vol. 33, no. 1, pp. 103-116, 2009. doi:10.1177/0309133309105657. [DOI](https://doi.org/10.1177/0309133309105657)
- [10] V. E. Brando, J. M. Anstee, M. Wettle, A. G. Dekker, S. R. Phinn, C. Roelfsema, "A physics based retrieval and quality assessment of bathymetry from suboptimal hyperspectral data," Remote Sensing of Environment, vol. 113, no. 4, pp. 755-770, 2009. doi:10.1016/j.rse.2008.12.003. [DOI](https://doi.org/10.1016/j.rse.2008.12.003)
- [55] S. Kay, J. D. Hedley, S. Lavender, "Sun glint correction of high and low spatial resolution images of aquatic scenes: A review of methods for visible and near-infrared wavelengths," Remote Sensing, vol. 1, no. 4, pp. 697-730, 2009. doi:10.3390/rs1040697. [DOI](https://doi.org/10.3390/rs1040697)

### 2005

- [46] J. D. Hedley, A. R. Harborne, P. J. Mumby, "Simple and robust removal of sun glint for mapping shallow-water benthos," International Journal of Remote Sensing, vol. 26, no. 10, pp. 2107-2112, 2005. doi:10.1080/01431160500034086. [DOI](https://doi.org/10.1080/01431160500034086)

### 2003

- [8] R. P. Stumpf, K. Holderied, M. Sinclair, "Determination of water depth with high-resolution satellite imagery over variable bottom types," Limnology and Oceanography, vol. 48, no. 1, part 2, pp. 547-556, 2003. doi:10.4319/lo.2003.48.1_part_2.0547. [DOI](https://doi.org/10.4319/lo.2003.48.1_part_2.0547)
- [39] B. R. Calder, L. A. Mayer, "Automatic processing of high-rate, high-density multibeam echosounder data," Geochemistry, Geophysics, Geosystems, vol. 4, no. 6, 2003. doi:10.1029/2002GC000486. [DOI](https://doi.org/10.1029/2002GC000486)

### 2001

- [31] G. C. Guenther, A. G. Cunningham, P. E. LaRocque, D. J. Reid, "Meeting the accuracy challenge in airborne lidar bathymetry," EARSeL eProceedings, vol. 1, no. 1, pp. 1-27, 2001 (20th EARSeL Symposium, Workshop on Lidar Remote Sensing of Land and Sea, Dresden, June 2000).

### 1999

- [9] Z. Lee, K. L. Carder, C. D. Mobley, R. G. Steward, J. S. Patch, "Hyperspectral remote sensing for shallow waters. 2. Deriving bottom depths and water properties by optimization," Applied Optics, vol. 38, no. 18, pp. 3831-3843, 1999. doi:10.1364/AO.38.003831. [DOI](https://doi.org/10.1364/AO.38.003831)

### 1984

- [17] W. Alpers, I. Hennings, "A theory of the imaging mechanism of underwater bottom topography by real and synthetic aperture radar," Journal of Geophysical Research, vol. 89, no. C6, pp. 10529-10546, 1984. doi:10.1029/JC089iC06p10529. [DOI](https://doi.org/10.1029/JC089iC06p10529)

### 1978

- [7] D. R. Lyzenga, "Passive remote sensing techniques for mapping water depth and bottom features," Applied Optics, vol. 17, no. 3, pp. 379-383, 1978. doi:10.1364/AO.17.000379. [DOI](https://doi.org/10.1364/AO.17.000379)
