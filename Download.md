# Latest JAFFA release #

[JAFFA-version-2.1.tar.gz](https://github.com/Oshlack/JAFFA/releases/download/version-2.1/JAFFA-version-2.1.tar.gz) - Major new release to support long reads such as ONT, and major speed up for short reads)

[JAFFA-version-1.09.tar.gz](https://github.com/Oshlack/JAFFA/releases/download/version-1.09/JAFFA-version-1.09.tar.gz)

# Reference files #

You will also need one of these supporting reference files:
  *  Default:
    - [JAFFA_REFERENCE_FILES_HG38_GENCODE22.V2.tar.gz](https://figshare.com/articles/online_resource/JAFFA_REFERENCE_FILES_HG38_GENCODE22_V2_tar_gz/13198538) - Files for hg38 (JAFFA 1.07+ assumes this reference by default)
  *  Hg19 and mm10 are also supported, but require you to follow the instructions [here](https://github.com/Oshlack/JAFFA/wiki/FAQandTroubleshooting#how-can-i-run-jaffa-with-hg19-or-mm10) in addition to download the reference below]
    - [JAFFA\_REFERENCE\_FILES\_HG19\_GENCODE19.tar.gz](https://figshare.com/articles/JAFFA_REFERENCE_FILES_HG19_GENCODE19_tar_gz/9210467) - Files for hg19 (JAFFA version 1 only)
    - [JAFFA\_REFERENCE\_FILES\_MM10\_GENCODEVM4.tar.gz](https://figshare.com/articles/Untitled_Item/9211226) - Files for mouse (mm10) (JAFFA version 1 only)

Please see [FAQandTroubleshooting](https://github.com/Oshlack/JAFFA/wiki/FAQandTroubleshooting#how-can-i-generate-the-reference-files-for-a-non-supported-genome) if you would like to generate your own reference files for JAFFA (e.g. for an unsupported genome).

# Datasets #

[Demo data](https://drive.google.com/open?id=0B1FwZagazjpcRnV4OFVUZlFIeUk) - See [Example](Example) for running the demo


Simulations from our papers:
  * BEERS (no fusions) - [BEERS\_1.fastq.gz](https://drive.google.com/open?id=0B1FwZagazjpccG9Pc193bXM1ajg) [BEERS\_2.fastq.gz](https://drive.google.com/open?id=0B1FwZagazjpcNUpySjBqVERiSlE)
  * MiSeq (120 fusions) -  [MiSeqSim\_1.fastq.gz](https://drive.google.com/open?id=0B1FwZagazjpcbVVFOXo5TERTRFk) 
[MiSeqSim\_2.fastq.gz](https://drive.google.com/open?id=0B1FwZagazjpcTWdQd1VvVlRhYTg) [MiSeqSim\_truth.tar.gz](https://drive.google.com/open?id=0B1FwZagazjpcMTRoRWdleEFOdWc)
  * ONT and PacBio (2500 fusions) - [LongReadFusionSimulation.tar.gz](https://ndownloader.figshare.com/files/27676470)

# Older versions of the code #

[JAFFA-version-1.08.tar.gz](https://github.com/Oshlack/JAFFA/releases/download/version-1.08/JAFFA-version-1.08.tar.gz) - This version fixes some broken links in the installation script.

[JAFFA-version-1.07.tar.gz](https://github.com/Oshlack/JAFFA/releases/download/version-1.07/JAFFA-version-1.07.tar.gz) - This version switches the default reference to hg38 with annotation, genecode version 22.

[JAFFA-version-1.06.tar.gz](https://github.com/Oshlack/JAFFA/archive/version-1.06.tar.gz) - This version fixes a bug from 1.05, where recurrent fusions in the Mitelman database weren't being flagged correctly

[JAFFA\_1.05.tar.gz](https://drive.google.com/open?id=0B1FwZagazjpccldFNVQwb3l2MGs) - Fusion gene names are now ordered by fusion gene orientation (previously gene names were listed alphabetically)

[JAFFA\_1.04.tar.gz ](https://drive.google.com/open?id=0B1FwZagazjpcdzlIRi1yMmpQeGs) - This version fixes an issue that caused the direct mode to be slow on some large dataset.

[JAFFA\_1.03.tar.gz ](https://drive.google.com/open?id=0B1FwZagazjpcTnNWSnFNWENYWVU) - Major improvements over 1.0 such as:
  * Reads that map to intronic, intergenic, and chrM regions are now first filtered out before running the pipeline. This improves the RAM and time requirements for the assembly and hybrid modes.
  * For the direct mode we now calculate spanning pairs
  * fusions classed as PotentialRegularTranscripts are no longer reported
  * we now threshold on 2 spanning reads for LowConfidence fusions (previously this was 1), to help remove library prep false positives.

[JAFFA\_1.0.tar.gz ](https://drive.google.com/open?id=0B1FwZagazjpccE42aVpjSGQzSFk) -This version is identical to 0.91. Improvements of 0.9 are that it works out the read length itself and includes a few bug fixes and checks. Thanks to Aliaksei Holik for correcting the bug in the spanning pairs calculation.

[JAFFA\_0.9.tar.gz ](https://drive.google.com/open?id=0B1FwZagazjpcLTFSYWY4THNHdlE)
