---
permalink: /news/
title: "What's new in SIRIUS"
---

## What's new in SIRIUS 6.6 {#SIRIUS-66}
[Read the full changelog (2026-11-27) here.]({{ "/changelog/#660-2026-11-27" | relative_url }})

<img src="{{ '/assets/features/intensity_filter.png' | relative_url }}" alt="SIRIUS feature: Filter by MS1 intensity" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Filter and sort by MS1 intensity:**]({{ "/gui/#filter-dialog" | relative_url }}) Focus on your most abundant features. Set a minimum peak height or peak area, either in raw counts or as a percentage of the strongest feature in the same run, and sort the feature list by intensity. Runs tagged as blank don't count towards a feature's intensity. You can also type a bare m/z value into the search bar to find features by precursor mass.
<div style="clear: both;"></div> 

<img src="{{ '/assets/features/compact_project.png' | relative_url }}" alt="SIRIUS feature: Smaller projects" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Smaller projects:**]({{ "/gui/#settings" | relative_url }}) Projects and custom databases now take much less disk space, and parts of large projects open faster. Compact a project created with an earlier version once to repair it. 
<div style="clear: both;"></div>

<img src="{{ '/assets/features/DDA-DIA.png' | relative_url }}" alt="SIRIUS feature: DIA preprocessing" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**DIA and all-ion fragmentation data (beta):**]({{ "/io/#dia-runs" | relative_url }}) SIRIUS can now preprocess LC-MS runs acquired data-independently. Just import your runs as usual: SIRIUS detects DIA acquisition automatically and assigns fragments to their precursors by co-elution, so the rest of the workflow works as for DDA data. Runs that contain only MS/MS spectra are matched to the features of your other runs.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/custom-db-import.png' | relative_url }}" alt="SIRIUS feature: Improved custom database import" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Improved custom database import:**]({{ "/io/#custom-dbs" | relative_url }}) Import structure tables exported from ChEMBL, the EPA CompTox Dashboard and other tools directly, because common column names are recognized. Structures can be given as SMILES or InChI. Exported databases can be imported again, you can start with an empty database and fill it later, and SIRIUS tells you which structures it could not read. Spectral libraries in MZmine's JSON format can now be imported too, and their collision energy ranges are kept.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/fragtree.png' | relative_url }}" alt="SIRIUS feature: More accurate fragmentation trees" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Fragmentation trees without isotopes:**]({{ "/methods-background/#fragmentation-trees" | relative_url }}) Isotope peaks in MS/MS spectra are now detected and removed before the fragmentation tree is computed, so they are no longer explained as fragments. Common fragments count towards the tree score again, and fluorinated losses and fragments (for example of PFAS) are scored like their hydrogen counterparts.
<div style="clear: both;"></div>



## What's new in SIRIUS 6.5.4 {#SIRIUS-654}
[Read the full changelog (2026-08-25) here.]({{ "/changelog/#654-2026-08-25" | relative_url }})

<img src="{{ '/assets/features/PFAS.png' | relative_url }}" alt="SIRIUS feature: PFAS detection" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**PFAS detection strategy:**]({{ "/methods-background/#pfas-detection" | relative_url }}) Integration of a specialized PFAS detection strategy as part of the pre-processing to merge PFAS detection with general small molecule annotation. Neural network-based fluorine prediction and homologous series detection trigger an expansion of the molecular formula search space to include high-fluorine candidates typically excluded by standard filters.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/reaction_sketcher.png' | relative_url }}" alt="SIRIUS feature: PFAS detection" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Reaction Workflows & Sketcher:**]({{ "/gui/#reaction-workflows" | relative_url }}) 
Generate transformation products to extend the search space by applying custom reactions. You can create a workflow of chemical reactions to be applied to your custom structure databases. Moreover, you can define your own chemical reactions using the Reaction Sketcher.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/search_filter.png' | relative_url }}" alt="SIRIUS feature: Faster search and filter" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Faster search and filter:**]({{ "/gui/#sort-filter" | relative_url }}) Search and filter results faster, giving you fine-grained control over criteria like confidence ranges, PFAS tags, executed annotation methods, and more.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/EAD.png' | relative_url }}" alt="SIRIUS feature: New scoring for EAD data" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Scoring for EAD data:**]({{ "/gui/#global-config" | relative_url }}) Electron-Activated Dissociation (EAD) uses precisely tuned electron energies to fragment a molecule's core backbone without stripping off fragile functional groups. We introduce a new fragmentation tree scoring that does not penalize radical losses. 
<div style="clear: both;"></div>

<img src="{{ '/assets/features/sample-type.png' | relative_url }}" alt="SIRIUS feature: Assign Sample Types to LCMS Runs" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Assign Sample Types to LCMS Runs:**]({{ "/gui/#lcms-import" | relative_url }})  We have introduced sample groups to streamline data comparison, starting with automated blank subtraction. You can now use the filter panel to hide signals from background noise and instrument contamination. Custom group definition and advanced comparisons will follow in future updates.
<div style="clear: both;"></div>


## What's new in SIRIUS 6.3.4 {#SIRIUS-634}
[Read the full changelog (2026-03-21) here.]({{ "/changelog/#634-2026-03-21" | relative_url }})

<img src="{{ '/assets/features/db_download.png' | relative_url }}" alt="SIRIUS feature: Library downloader" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Downloadable Libraries:**]({{ "/gui/#custom-database-import" | relative_url }}) A curated spectral library containing high-quality public spectra from major repositories—including GNPS (Global Natural Products Social Molecular Networking), MassBank, and MsnLib—is available for direct download and integration.
<div style="clear: both;"></div>


<img src="{{ '/assets/features/db_export.png' | relative_url }}" alt="SIRIUS feature: db exporter" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Transformation Product Database Export:**]({{ "/gui/#custom-database-import" | relative_url }})
This exporter converts BioTransformer outputs into structured reference databases formatted as `.tsv` (Tab-Separated Values) or `.sdf` (Structure-Data File) files.
<div style="clear: both;"></div>


<img src="{{ '/assets/features/substructure_export.png' | relative_url }}" alt="SIRIUS feature: substructure annotation export" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Export publication-ready figures of fragmentation patterns:**]({{ "/gui/#substructure-tab" | relative_url }})
Substructure annotations on the measured spectrum as well as (analog) spectral matches can  now be exported as high-quality vector graphics in SVG (Scalable Vector Graphics) format.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/jump.png' | relative_url }}" alt="SIRIUS feature: direct navigation" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
**Multi-View Navigation:**
SIRIUS facilitates rapid data exploration across different result views. In the [LC-MS view]({{ "/gui/#lcms-tab" | relative_url }})  and [Homologous Series view]({{ "/gui/#KMD-tab" | relative_url }}), you can now directly navigate (jump) via right-click context menu to related features.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/sketcher-duplicates.png' | relative_url }}" alt="SIRIUS feature: Sketcher duplicate check" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Duplicate Check in Structure Sketcher:**]({{ "/gui/#structure-sketcher" | relative_url }})
If your manually modified structure is already in the candidate list, you will get a warning, that the Structure candidate already exists.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/toolchain.png' | relative_url }}" alt="SIRIUS feature: avoid re-computation" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Avoid redundant re-computations:**]({{ "/gui/#compute-dialog" | relative_url }})
You can now manually force to override automatic tool selection in the computation panel if you already have intermediate results and wish to avoid redundant re-computation of computationally intensive jobs.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/import_filter.png' | relative_url }}" alt="SIRIUS feature: High-res filter" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**High-resolution filter for spectral libraries:**]({{ "/gui/#custom-database-import" | relative_url }})
The spectral library importer now includes an automated Instrument Filter. When importing large public or custom spectral libraries, this filter automatically retains high-resolution MS/MS spectra while excluding low-resolution or incompatible gas chromatography-mass spectrometry (GC-MS) data.
<div style="clear: both;"></div>

## What's new in SIRIUS 6.3.1 {#SIRIUS-631}
[Read the full changelog (2025-09-18) here.]({{ "/changelog/#631-2025-09-18" | relative_url }})

<img src="{{ '/assets/features/summary_export.png' | relative_url }}" alt="SIRIUS feature: improved result export" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Improved export of results:**]({{ "/gui/#data-export" | relative_url }})
When exporting summary files, you can now choose to append a `SIRIUS_` prefix to all summary column headers for better identification when merging data in external tools. Also, you can now export identification data formatted specifically for ChemVista using a `Formula only` export mode.
<div style="clear: both;"></div>


## What's new in SIRIUS 6.3.0 {#SIRIUS-630}
[Read the full changelog (2025-08-17) here.]({{ "/changelog/#630-2025-08-17" | relative_url }})

<img src="{{ '/assets/features/sketcher.png' | relative_url }}" alt="SIRIUS feature: Structure Sketcher" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Structure Sketcher:**]({{ "/gui/#structure-sketcher" | relative_url }})
SIRIUS integrates an interactive Structure Sketcher tool. This feature allows you to manually modify existing database candidate structures and instantly re-score them against the predicted molecular fingerprint.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/lcms-align.png' | relative_url }}" alt="SIRIUS feature: LC-MS pre-alignment" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
**Improved LC-MS pre-alignment:** using only high-quality features designed to increase processing speed and alignment robustness.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/mouseover.png' | relative_url }}" alt="SIRIUS feature: mouseover preview" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
**Mouseover preview for structures:**
To streamline the exploration of large candidate lists in the "Structures" and "De Novo Structures" views without requiring continuous clicking or opening separate windows, the user interface now includes an interactive mouseover preview feature.  
<div style="clear: both;"></div>


## What's new in SIRIUS 6.2.0 {#SIRIUS-620}
[Read the full changelog (2025-05-30) here.]({{ "/changelog/#620-2025-05-30" | relative_url }})

<img src="{{ '/assets/features/biotransformer.png' | relative_url }}" alt="SIRIUS feature: MSNovelist" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Biotransformer 3.0 integration:**]({{ "/gui/#custom-database-import" | relative_url }})
BioTransformer is now seamlessly integrated directly into the software. This integration streamlines the process of generating bio-transformations, as they can now be automatically created during the custom database import process.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/substructure_annotation.png' | relative_url }}" alt="SIRIUS feature: Substructure annotations for analog matches" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Substructure validation by spectral library analog search:**]({{ "/gui/#substructure-tab" | relative_url }})
To validate structure hits for unknown compounds, SIRIUS utilizes analog spectral matching to identify structurally related compounds.
By highlighting shared substructure explanations and neutral losses observed in analogs you can verify if the shared structural core of a spectral library analog explains the observed data.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/KMD.png' | relative_url }}" alt="SIRIUS feature: Kendrick Mass Defect plots for homologous series" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Kendrick Mass Defect plots for homologous series:**]({{ "/gui/#KMD-tab" | relative_url }})
SIRIUS integrates Kendrick Mass Defect (KMD) plots to help you rapidly visualize, group, and annotate structurally related molecules that share a common scaffold but differ by repeating units without requiring prior library matches.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/software-tour.png' | relative_url }}" alt="SIRIUS feature: Software Tour" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
**Software tour guides:**
SIRIUS includes an interactive Software Tour Guide. This guided onboarding system initiates automatically upon the first launch of the software or can be manually triggered at any time from the main menu. The tour uses contextual overlays, tooltips, and step-by-step walkthroughs to familiarize you with the  software.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/global-db.png' | relative_url }}" alt="SIRIUS feature: Global database selection" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Global database selection:**]({{ "/gui/#compute-dialog" | relative_url }})
To ensure consistency throughout all selected workflow steps, SIRIUS now utilizes a global database selection architecture.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/lcms-view.png' | relative_url }}" alt="SIRIUS feature: Improved result views" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Improved result views:**]({{ "/gui/#visualize-results" | relative_url }})
The LC-MS View and the Library Matches View have been redesigned.
LC-MS pre-processing is now enhanced with advanced adduct network visualization, smarter sample sorting, and clearer color highlighting, while the upgraded spectral library search streamlines your data analysis by displaying all identity and analog matches in a single, comprehensive view.
<div style="clear: both;"></div>

## What's new in SIRIUS 6.1.1 {#SIRIUS-611}
[Read the full changelog (2025-01-22) here.]({{ "/changelog/#611-2025-01-22" | relative_url }})

<img src="{{ '/assets/features/compute-presets.png' | relative_url }}" alt="SIRIUS feature: Compute presets" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Computation presets**:]({{ "/gui/#computation-presets" | relative_url }}) Predefined computation presets for different applications: a `default` workflow for general applications, a `DB-Search` workflow designed for users focused solely on structure database hits, and an `MS1` workflow for MS1-only data.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/fast_spectral_search.png' | relative_url }}" alt="SIRIUS feature: Fast Spectral Search" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Spectral library search now more than 10x faster**]({{ "/methods-background/#spectral-library-search" | relative_url }}) using efficient dynamic programming and grouping by structure.
<div style="clear: both;"></div>

## What's new in SIRIUS 6.1.0 {#SIRIUS-610}
[Read the full changelog (2025-01-04) here.]({{ "/changelog/#610-2025-01-04" | relative_url }})

<img src="{{ '/assets/features/coloring.png' | relative_url }}" alt="SIRIUS feature: New Coloring Scheme" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
**New Color Scheme:**
New color scheme with more consistent coloring throughout the whole identification process, including consistent top hit highlighting.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/toolchain.png' | relative_url }}" alt="SIRIUS feature: Streamlined Workflows" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Streamlined Workflows:**]({{ "/gui/#compute-dialog" | relative_url }})
Tools auto-enable/disable based on [workflow principles]({{ "/cli/#basic-principles" | relative_url }}), with new presets for saving and reloading setups.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/lcms-view.png' | relative_url }}" alt="SIRIUS feature: LC-MS/MS preprocessing" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Detect More Features:**]({{ "/gui/#lcms-tab" | relative_url }})
Enhanced LC-MS/MS preprocessing with improved feature detection, [adduct assignment]({{ "/adducts/" | relative_url }}), and sensitivity.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/welcome_page.png' | relative_url }}" alt="SIRIUS feature: Welcome-Page Redesign" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Welcome-Page Redesign:**]({{ "/gui/#overview" | relative_url }})
The central hub for account management, network status monitoring, and learning resources.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/result_views.png' | relative_url }}" alt="SIRIUS feature: Result Views" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Improved Result Views:**]({{ "gui/#visualize-results" | relative_url }})
Enhanced result views for smoother analysis.
<div style="clear: both;"></div>

## What's new in SIRIUS 6.0.5 / 6.0.6 {#SIRIUS-605-606}
[Read the full 6.0.6 changelog (2024-09-28) here.]({{ "/changelog/#606-2024-09-28" | relative_url }})\\
[Read the full 6.0.5 changelog (2024-09-02) here.]({{ "/changelog/#605-2024-09-02" | relative_url }})

<img src="{{ '/assets/features/export_results.png' | relative_url }}" alt="SIRIUS feature: Export Results" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Export your results:**]({{ "/gui/#data-export" | relative_url }})
New export options and file formats for writing summaries in the CLI and GUI. In addition, you can export a Feature quality summary, as well as a ChemVista summary file which can be imported directly to the Agilent ChemVista software.
<div style="clear: both;"></div>

## What's new in SIRIUS 6 {#SIRIUS-6}
[Read the full changelog (2024-06-03) here.]({{ "/changelog/#600-2024-06-03" | relative_url }})

### Annotation Features: {#SIRIUS-6-annotation}

<img src="{{ '/assets/features/MSnovelist.png' | relative_url }}" alt="SIRIUS feature: MSNovelist" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Discover Truly Novel Molecules:**]({{ "/gui/#MSNovelist-denovo-structure" | relative_url }})
Don't be limited by finite databases. Neither spectral libraries nor molecular structure databases. The next building block in structure elucidation for the unknowns. Our De Novo Structure Generation builds candidates from scratch using predicted fingerprints—perfect for identifying compounds that don't exist in any library yet.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/expansive_search.png' | relative_url }}" alt="SIRIUS feature: Expansive Search" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Be sure to not miss a good candidate:**]({{ "/methods-background/#expansive-search" | relative_url }})
Expansive search allows for structure database searches in user-selected databases with a confidence score-based fallback on PubChem.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/bottom_up.png' | relative_url }}" alt="SIRIUS feature: Bottom-up search" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Faster molecular formula identification:**]({{ "/methods-background/#bottom-up" | relative_url }})
Shrink the molecular formula space without limiting yourself to database compounds. Use our bottom-up search to narrow down to MS/MS-explainable formula candidates.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/coloring.png' | relative_url }}" alt="SIRIUS feature: New Molecular Fingerprint" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**New Molecular Fingerprint:**]({{ "/methods-background/#molecular-fingerprint" | relative_url }})
Introducing a new molecular fingerprint with a more representative set of molecular properties to enhance key functionalities for structure elucidation.
<div style="clear: both;"></div>



### Validation Features: {#SIRIUS-6-validation}

<img src="{{ '/assets/features/spectral_search.png' | relative_url }}" alt="SIRIUS feature: Spectral Search" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Seamless Integration of Spectral Library Search:**]({{ "/gui/#spectral-library-matching" | relative_url }})
Smooth integration of your long-established annotation workflow of in-house suspect libraries with comprehensive structure annotation by SIRIUS.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/approx-confidence.png' | relative_url }}" alt="SIRIUS feature: Approximate Confidence Score" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Redefined confidence score for similar compounds:**]({{ "/methods-background/#confidence-score-modes" | relative_url }})
Select our redefined confidence score when searching for approximate structure hits for more precise results.
<div style="clear: both;"></div>

### Software features: {#SIRIUS-6-software}

<img src="{{ '/assets/features/API.png' | relative_url }}" alt="SIRIUS feature: API" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Application Programming Interface (API)**:]({{ "/quick-start/#API" | relative_url }})
To support automated, high-throughput computational workflows and enable seamless integration with modern bioinformatics infrastructure, SIRIUS features a fully integrated local REST API. While the GUI and CLI are ideal for interactive and batch processing, the REST API exposes the complete analytic core of SIRIUS as a headless background service. 
<div style="clear: both;"></div>


<img src="{{ '/assets/features/dark-mode.png' | relative_url }}" alt="SIRIUS feature: Dark Mode" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
**SIRIUS dark mode:**
SIRIUS now features a fully integrated Dark Mode. Implementing a dark theme extends beyond aesthetic preference, providing reduced eye fatigue as well as enhanced visual contrast.
<div style="clear: both;"></div>

<img src="{{ '/assets/features/nitrite_database.png' | relative_url }}" alt="SIRIUS feature: Nitrite Database" style="float: left; margin-right: 20px; width: 200px; max-width: 30%;">
[**Nitrite database for better performance:**]({{ "/io/" | relative_url }})
SIRIUS has fundamentally changed how project data is stored and managed. The software has transitioned from the traditional file-based directory structure to an embedded, transactional Nitrite database. This architectural shift was necessary to overcome the physical performance bottlenecks of modern filesystems when processing high-throughput, untargeted metabolomics datasets containing thousands of metabolic features.
<div style="clear: both;"></div>
