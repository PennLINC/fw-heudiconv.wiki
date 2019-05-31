In this tutorial we'll walk through the process of curating a dataset into BIDS on Flywheel using `fw-heudiconv`. This assumes you've installed the gear/software on your Flywheel instance (if you're using the Web GUI) or on your machine (if you're using the command line tools), as described in the [Quick Start Guide](https://github.com/PennBBL/fw-heudiconv/wiki/Quick-Start-Guide). This tutorial assumes you have a project on Flywheel with Nifti imaging files.

The tutorial will cover 1) figuring out what the heuristic needs, 2) writing the heuristic script, 3) and curating the dataset.

Step 1: Understanding Your Dataset in the Context of BIDS
---
Before you can curate the dataset into BIDS, it's important to be able to predict how your dataset should look in BIDS. If you don't know what BIDS is, check [this description](https://github.com/PennBBL/fw-heudiconv/wiki/Flywheel-HeuDiConv-Explained#bids) or the official [readthedocs.io](https://bids-specification.readthedocs.io).

Once you understand what BIDS is, use the tabulation tool to extract and summarise sequence info from your dataset on Flywheel. This step assumes you have Nifti files in your project, each derived from a DICOM imaging file, because the sequence information for each scan is stored in the DICOM header.

**At the command line**
```
fw-heudiconv-tabulate --project 'gear_testing' --path .
```
Use the flags `--subject <subject list>` and/or `--session <sessions list>` to filter, and `--dry_run` to only print to console and not download. Otherwise, `fw-heudiconv` will download the output to the location specified in `--path`.

**In the GUI**
1. Select a session in your project.
2. Click "Run Gear" from the Acquisition Viewer.
3. Select "Analysis Gear" and select "Flywheel HeuDiConv".
4. An input file is necessary; use a dummy file for now, it's a benign feature.
5. In the "Configuration" tab, type "Tabulate" into the "Action" field, to tabulate your dataset.
6. In the "Configuration" tab, check/uncheck "Do whole project", based on your preference. If not checked, `fw-heudiconv` will operate only on the session the gear initiated from.
7. In the "Configuration" tab, check/uncheck "Dry run". Using dry run at this point is also benign, since no files are being manipulated. Dry run just prints all the info to the console, which is stored in the gear log. Otherwise, it will save the output file to the gear output.
8. Hit "Run Gear"

**The Output**

The output is a tab-separated file that summarises sequence information for the query. Only unique combinations of a handful of columns are shown, to reduce redundancy in case your project has a large number of scans. Here's an example (some columns have been removed for potential PHI):

| total_files_till_now | example_dcm_file                                             | series_id                | dcm_dir_name                        | dim1 | dim2 | dim3 | dim4 | TR   | TE      | protocol_name           | is_motion_corrected | is_derived | series_description      | sequence_name | image_type                                         | series_uid                                                  | 
|----------------------|--------------------------------------------------------------|--------------------------|-------------------------------------|------|------|------|------|------|---------|-------------------------|---------------------|------------|-------------------------|---------------|----------------------------------------------------|-------------------------------------------------------------| 
| 132                  | 1.3.12.2.1107.5.2.43.167024.2018032214133547261103733.MR.dcm | 5c1a86f09011bd00153695c4 | B0map_onesizefitsall_v4_4_e1.nii.gz | 64   | 64   | 88   | -1   | 1.01 | 0.00471 | B0map_onesizefitsall_v4 | False               | False      | B0map_onesizefitsall_v4 | _fm2d2        | ('ORIGINAL', 'PRIMARY', 'M', 'ND')                 | 1.3.12.2.1107.5.2.43.167024.2018032214115437323103464.0.0.0 | 
| 44                   | 1.3.12.2.1107.5.2.43.167024.2018032214133585093003820.MR.dcm | 5c1a86f09011bd00113694c9 | B0map_onesizefitsall_v4_5_ph.nii.gz | 64   | 64   | 44   | -1   | 1.01 | 0.00717 | B0map_onesizefitsall_v4 | False               | False      | B0map_onesizefitsall_v4 | _fm2d2        | ('ORIGINAL', 'PRIMARY', 'P', 'ND')                 | 1.3.12.2.1107.5.2.43.167024.2018032214115437324503465.0.0.0 | 
| 411                  | 1.3.12.2.1107.5.2.32.35069.2015101914203476145443522.MR.dcm  | 5c1a7fed9011bd0014368e4e | b0map_v4_6_e1.nii.gz                | 64   | 64   | 88   | -1   | 1.05 | 0.00406 | b0map_v4                | False               | False      | b0map_v4                | _fm2d2r       | ('ORIGINAL', 'PRIMARY', 'M', 'ND')                 | 1.3.12.2.1107.5.2.32.35069.2015101914184868390743166.0.0.0  | 
| 411                  | 1.3.12.2.1107.5.2.32.35069.2015101914203476145443522.MR.dcm  | 5c1a7fed9011bd0014368e4e | b0map_v4_6_e2.nii.gz                | 64   | 64   | 88   | -1   | 1.05 | 0.00652 | b0map_v4                | False               | False      | b0map_v4                | _fm2d2r       | ('ORIGINAL', 'PRIMARY', 'M', 'ND')                 | 1.3.12.2.1107.5.2.32.35069.2015101914184868390743166.0.0.0  | 
| 1677                 | 1.3.12.2.1107.5.2.32.35069.201510191422558417862742.MR.dcm   | 5c1a7fec9011bd0015368c08 | bbl1_restbold_mb6_742_8.nii.gz      | 448  | 448  | 742  | -1   | 0.5  | 0.03    | bbl1_restbold_mb6_742   | False               | False      | bbl1_restbold_mb6_742   | epfid2d1_64   | ('ORIGINAL', 'PRIMARY', 'M', 'MB', 'ND', 'MOSAIC') | 1.3.12.2.1107.5.2.32.35069.201510191420455048143619.0.0.0   | 
| 935                  | 1.3.12.2.1107.5.2.32.35069.2015101914323462523363679.MR.dcm  | 5c1a7fed9011bd0014368e4c | bbl1_restbold1_124_9.nii.gz         | 448  | 448  | 124  | -1   | 3    | 0.032   | bbl1_restbold1_124      | False               | False      | bbl1_restbold1_124      | _epfid2d1_64  | ('ORIGINAL', 'PRIMARY', 'M', 'ND', 'MOSAIC')       | 1.3.12.2.1107.5.2.32.35069.2015101914293922341852056.0.0.0  | 
| 537                  | 1.3.12.2.1107.5.2.43.167024.2018032214185313767709937.MR.dcm | 5c1a86f09011bd0013369952 | ep2d_effort1_236_6.nii.gz           | 448  | 448  | 236  | -1   | 3    | 0.03    | ep2d_effort1_236        | False               | False      | ep2d_effort1_236        | _epfid2d1_64  | ('ORIGINAL', 'PRIMARY', 'M', 'ND', 'MOSAIC')       | 1.3.12.2.1107.5.2.43.167024.2018032214135115699603908.0.0.0 | 
| 771                  | 1.3.12.2.1107.5.2.43.167024.2018032214343969862950630.MR.dcm | 5c1a86f09011bd001436a0e5 | ep2d_effort2_236_7.nii.gz           | 448  | 448  | 234  | -1   | 3    | 0.03    | ep2d_effort2_236        | False               | False      | ep2d_effort2_236        | _epfid2d1_64  | ('ORIGINAL', 'PRIMARY', 'M', 'ND', 'MOSAIC')       | 1.3.12.2.1107.5.2.43.167024.2018032214283117672136244.0.0.0 | 

Using this table, we can attempt to construct a heuristic.

Step 2: Writing a Heuristic File
---
