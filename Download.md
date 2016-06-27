# Current JAFFA code #

[JAFFA-version-1.07.tar.gz](https://github.com/Oshlack/JAFFA/archive/version-1.07.tar.gz) - This version switches the default reference to hg39 with annotation, genecode version 22.

# Reference files #

You will also need one of these supporting reference files:
  * [JAFFA\_REFERENCE\_FILES\_HG38\_GENCODE22.tar.gz](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/JAFFA_REFERENCE_FILES_HG38_GENCODE22.tar.gz) - Files for hg38 (JAFFA 1.07 assumes this reference by default), or
  * [JAFFA\_REFERENCE\_FILES\_HG19\_GENCODE19.tar.gz](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/JAFFA_REFERENCE_FILES_HG19_GENCODE19.tar.gz) - Files for hg19
  * [JAFFA\_REFERENCE\_FILES\_MM10\_GENCODEVM4.tar.gz](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/JAFFA_REFERENCE_FILES_MM10_GENCODEVM4.tar.gz) - Files for mouse (mm10)

Please see [FAQandTroubleshooting](FAQandTroubleshooting) for instructions on running JAFFA with either the hg38 or mm10 reference.

# Datasets #

[Demo data](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/Demo_Data.tar.gz) - See [Example](Example) for running the demo


Simulations from our paper:
  * BEERS (no fusions) - [BEERS\_1.fastq.gz](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/BEERS_1.fastq.gz) [BEERS\_2.fastq.gz](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/BEERS_2.fastq.gz)
  * MiSeq (120 fusions) -  [MiSeqSim\_1.fastq.gz](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/MiSeqSim_1.fastq.gz) [MiSeqSim\_2.fastq.gz](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/MiSeqSim_2.fastq.gz) [MiSeqSim\_truth.tar.gz] (https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/MiSeqSim_truth.tar.gz)

# Older versions of the code #

[JAFFA-version-1.06.tar.gz](https://github.com/Oshlack/JAFFA/archive/version-1.06.tar.gz) - This version fixes a bug from 1.05, where recurrent fusions in the Mitelman database weren't being flagged correctly

[JAFFA\_1.05.tar.gz](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/JAFFA_1.05.tar.gz) - Fusion gene names are now ordered by fusion gene orientation (previously gene names were listed alphabetically)

[JAFFA\_1.04.tar.gz ](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/JAFFA_1.04.tar.gz) - This version fixes an issue that caused the direct mode to be slow on some large dataset.

[JAFFA\_1.03.tar.gz ](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/JAFFA_1.03.tar.gz) - Major improvements over 1.0 such as:
  * Reads that map to intronic, intergenic, and chrM regions are now first filtered out before running the pipeline. This improves the RAM and time requirements for the assembly and hybrid modes.
  * For the direct mode we now calculate spanning pairs
  * fusions classed as PotentialRegularTranscripts are no longer reported
  * we now threshold on 2 spanning reads for LowConfidence fusions (previously this was 1), to help remove library prep false positives.

[JAFFA\_1.0.tar.gz ](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/JAFFA_1.0.tar.gz) -This version is identical to 0.91. Improvements of 0.9 are that it works out the read length itself and includes a few bug fixes and checks. Thanks to Aliaksei Holik for correcting the bug in the spanning pairs calculation.

[JAFFA\_0.9.tar.gz ](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/JAFFA_0.9.tar.gz)

[JAFFA\_REFERENCE\_FILES\_0.80.tar.gz ](https://googledrive.com/host/0B1FwZagazjpcQU9IaURTVzd6Ym8/JAFFA_REFERENCE_FILES_0.80.tar.gz) - Files for the GENCODE reference transcriptome version 17