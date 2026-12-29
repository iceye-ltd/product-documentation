# Change Log

<!---
<span style="color:darkred">[TODO] keep track of changes here and add to changelist</span>.
-->

| Date | Version  | Comment |
|:----:|:-------:|:-------|
| Dec 2026 | 6.1.0 | Corrected the incidence angle conversion for Cloud Optimized GeoTIFF products: `iceye:incidence_angle_coeffs` is a polynomial in the zero-based range pixel index, not in the ground range distance in metres. The ground range formula applies to legacy products only. Stated the argument, units and coefficient order of `iceye:incidence_angle_coeffs` and `iceye:ground_to_slant_coeff` in the Metadata Reference. |
| 24th Sep 2026 | 6.0.8 | Renamed RGIQE to SAR Information Density (SID). Imaging-mode NESZ, SID and RNIIRS are now scene-centre ranges (best–worst producer and performant incidence), not a single figure. In-scene NESZ is not specified. SID scores the radar collection; the look term is not inside the Shannon-Hartley SNR. Added Generation 4 to Table 1-1. Added information on files included with each data product. Added information on shadows-down data orientation. |
| 21st May 2026 | 6.0.7   | Addition of 1-hour delivery time option to the service levels. 
| 5th Feb 2026 | 6.0.6   | Availability of Cloud Optimized GeoTIFF CSI and VID products. Scan Wide imaging mode reliability updated to 90%. Updated product file sizes and dynamic range bit depth from legacy to Cloud Optimized GeoTIFF format values. 
| 2nd Jan 2026 | 6.0.5   | Variable imaging time replaces fixed imaging times for all Spot and Dwell modes. Revised azimuth resolution and number of azimuth looks for all Dwell modes. Legacy formats deprecation timeline.  |
| 11th Aug 2025 | 6.0.4   | Addition of Scan Wide imaging mode | 
| 2nd Feb 2025 | 6.0.3   | Addition of Spot Fine 1-look and Spot Fine 2-looks imaging mode variants | 
| 20th Jan 2025 | 6.0.2   | Fixed broken table with information on cancellation policy | 
| 11th Oct 2024 | 6.0.1   | Addition of Dwell Precise imaging mode | 
| 15th Sep 2024 | 6.0.0   | Product Guide re-structured as Product Specification | 
| 12th Jul 2024 | 5.2.8   | Updated fonts and colors to new ICEYE brand. Fixed search.| 
| 26th Jun 2024 | 5.2.7   | Removed references to polyfill.io domain.| 
| 11th March 2024 | 5.2.4  | Addition of Dwell Fine imaging characteristics and data product parameters. Upcoming CPX format renamed GeoTIFF SLC. Upcoming AML format renamed Cloud-optimized GeoTIFF GRD.
| 20th Jan 2024 | 5.2.3  | Revision of performant and time-dominant incidence angle ranges for multiple imaging modes
| 17th Dec 2023 | 5.2.2  | Addition of preview documentation for upcoming new formats CPX and AML
| 3rd Nov 2023 | 5.2.1  | Addition of documentation for Colorized Sub-aperture Image (CSI) and SAR Video (VID) produtcs
| 13th Jun 2023 | 5.2.0  | Addition of Spot Fine Imaging Characteristics and Data Product Parameters. Fleet summary modified to reflect capabilities of new Generation 3 satellites.
| 1st Feb 2023 | 5.1.2  | Addition of Spot Extended Dwell Imaging Characteristics
| 1st Dec 2022 | 5.1.1  | Removed reference to NaN values in SLC Data Product <br> Added change log (this page) <br> Corrected typo in stack time image under Product Ordering <br> Added geospatial validation report to June 2022. <br> Moved **Foundations** into a new section rather than under format specification. <br> Typo *ellipsoid* to *geoid* under RPC information <br> Removed stale page on image data formats|
| 19 Aug 2022  | 5.1.0  | Updated metadata to be version 2.4 |
| 7 Apr 2022   | 5.0.0  | First release of online product documentation |
| 1 Nov 2021   | 4.2.1  | First online version following ICEYE Product Guide V4.2|
