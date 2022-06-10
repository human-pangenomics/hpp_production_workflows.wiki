# HG002 assembly pipelines and best practices
In this page we collect best practices for genome assembly based on our bakeoff study and production.

## HG002 bakeoff

Based on an extensive comparison between different assembly strategies [Jarvis, Formenti et al.](https://www.biorxiv.org/content/10.1101/2022.03.06.483034v1.full), we developed a pipeline that combines the best practices of all approaches and used it to generate a higher-quality diploid de novo assembly (see schematics below).

### Overview Of Steps Performed
- Removal of reads containing adaptors using [HiFiAdapterFilt](https://github.com/sheinasim/HiFiAdapterFilt);
- Generation of HiFi maternal and paternal contigs with the graph-based haplotype phasing of [Trio Hifiasm](https://github.com/chhylp123/hifiasm);
- Independent scaffolding of the maternal and paternal HiFi-based contigs with maternal and paternal Bionano optical maps;
- Manual evaluation of conflicts between the HiFi contigs and Bionano optical maps;
- Further scaffolding the paternal and maternal assemblies with haplotype-filtered ([Meryl](https://github.com/marbl/meryl)) Hi-C (OmniC) data and [Salsa](https://github.com/marbl/SALSA);
- [Manual curation](https://doi.org/10.1093/gigascience/giaa153) using Hi-C contact maps;
- Gap filling with [a custom pipeline](https://github.com/gf777/misc/tree/master/HPRC%20HG002/for_filling). Polishing of draft ONT-UL contigs assembled with [Flye](https://github.com/fenderglass/Flye) to increase consensus accuracy. Variant calls were generated using Medaka on ONT long reads, and filtered with [Merfin](https://github.com/arangrhie/merfin) using kmers from Illumina short reads
- A final round [Manual curation](https://doi.org/10.1093/gigascience/giaa153)
- Removal of bacterial, viral and mitochondrial contaminants

### Notes
* Performing adapter filtering before assembly prevents adapters from being integrated into the final assembly -- which requires masking downstream.
Note that the HPRC's production [assembly WDL](https://github.com/human-pangenomics/hpp_production_workflows/blob/master/assembly/wdl/workflows/trio_hifiasm_assembly_yak_input_cutadapt.wdl) has switched over to CutAdapt as it was found to be faster and more sensitive.

* Removal of contaminants can be (and probably should be) performed directly after assembly. The HG002 genome from [Jarvis, Formenti et al.](https://www.biorxiv.org/content/10.1101/2022.03.06.483034v1.full) was screened both by Kerstin and upon upload of the assembly to Genbank. After aligning the genome to CHM13, however, some contigs were found to not map. BLASTing the unaligned contigs produced hits in non human organisms indicating that the decontamination pipelines missed some non-human sequence. Two new tools are now available and they should make checking for contamination in human assemblies easier. The first is a WDL from the [HPRC](https://github.com/human-pangenomics/hpp_production_workflows/blob/master/QC/wdl/tasks/contamination.wdl) which runs VecScreen among other tools. The other, [FCS-genome](https://ftp.ncbi.nlm.nih.gov/pub/murphyte/FCS/FCS-genome/fcs_genome_readme.html)is from NCBI.

