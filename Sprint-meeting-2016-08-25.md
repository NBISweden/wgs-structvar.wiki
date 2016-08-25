### Late kick-off, 2016 08 25
Present: Sverker, Anna K, Pall, Johan, Francesco, Sverker, Niklas, Samuel, Jesper

** 9.30 - 10.15 Presentation of background, benchmarks and decisions, and workflow status (Pall) **

* Benchmarks suffer from very limited high qual dataset. Some good data is available from Genome-in-bottle (GIB). Manta generally performs well and is becoming regarded as the "standard" SV caller. Intersect Manta/Fermi gives high precision in Palls benchmarks (if that is desired). 

* The current workflow is implemented in NextFlow (synergy with RNAseq and Somatic Variant Calling). It includes options to run Manta and/or Fermi. It is working and has been tested with a full WGS genome on Milou. 

* TIDDIT (developed by Jesper et al) is a new caller (originally aimed at +1kbp events) which is soon at release. It could be added to the pipeline too. GenomeSTRIP is the preferred caller by the Sullivan NP; it holds both a cohort caller module and a cohort genotyping model. Hard to install, Pall is working on it. 

Francesco has tried to run Manta and TIDDIT 986 SweRef genomes, and filter 1 sample against the resulting TIDDIT database: Results are promising, 5 interchromosomal events were found (of 0 known) and 73 intrachromosomal (of ~20 known). 

**10.30 - 12.00 Discussion on potential additions/edits of the design. **

