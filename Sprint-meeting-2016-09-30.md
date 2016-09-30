Friday Sep 30, 9.30-12.00, on-site at the ground floor (E10:1309) in Navet, BMC Uppsala (no video planned). 

### Goals

* Finish basic annotation. Annotation will be done at the vcf from each caller separately, and then also run an additional round on the intersected vcf between Manta/Fermi (if that is done).

Done:
vep as default. SNPeff works also. 

No bedfiles. Trying to use native vcf files only. 
Interesting complications in vcf interpretations. 


* Finish implementation of TIDDIT + CNVnator.

Not fully implemented yet. 


* Test-result presentation: Test current WF on Irma in NGI production environment. (Francesco, sync directly with Johan)

Problem to run on Irma due to no Internet connect. New implementation support non-Internet runs. Not yet tested on Irma due to heavy load on Francesco and Irma. 


* Benchmarking: Add GenomeSTRIP calls to Palls benchmarking stats. Find out what can be done with the GenomeSTRIP genotyping module. (Pall, sync with Anna/Jin)

- Preprocessing. 
- Discovery. Deletion caller. 
- Genotyping. Deletion. CNV. Probably not other struct var. 

Needs to run as a GATK queue, so messy to interact with SLURM. There should be libs at Milou/NGI to get this to work. 


* Decision: What caller(s) to run in SweRef SV 1.0. Clear alternatives for how to do genotyping.

Decision: Manta to run for SweRef SV 1.0. 



#### Discussion: SweRef resource and StructVar WF

Propose to 
* create "event histograms" from INS, DUP, DEL from SweRef
* implement a new WF feature that can filter events based on events histograms in user samples


#### Next sprint mid Oct Mon 24 Oct 9-11

Goals

* Implement feature:  Histogram filtering in WF (Pall -> Johan)
* Implement process: To go from histogram bed-tracks to visualize in SweRef Exac browser (Pall to provide Daniel with dummy tracks)
* Run: WF with Manta on SweRef on Irma (Johan -> Francesco)
* Benchmarking: Add GenomeSTRIP calls to Palls benchmarking stats. Find out what can be done with the GenomeSTRIP genotyping module. (Pall, sync with Anna/Jin)
* Finish implementation of TIDDIT + CNVnator.






  




 
