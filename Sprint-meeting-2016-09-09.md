## Sprint meeting Friday 2016-09-09 at 9.15-10.00 (video conf)

Physical meeting room: Uppsala BMC, E10:3314

Virtual meeting room: SciLifeLab@vconf.kth.se ; Pinkod: 8800; Rumsnummer: 9909 
* SIP/H323: connect to SciLifeLab@vconf.kth.se. 
* Web browser: https://vconf.kth.se/. Set SciLifeLab as conference room and ad your name below 

### Status of the goals for this sprint

**Implement basic annotation (with SNPeff, vep)**

Status: Almost there. 


**Implement TIDDIT and CNVnator as an additional (optional) callers**

Status: Almost there. 


**Notes and discussion**

Suggested to use vcf rather than bed format as output also for intersect calls (Manta/Fermi).

Pall has not yet had time to install GenomeSTRIP; still kept as a goal for next sprint as planned. 

We had a discussion about how various callers perform, in particular for large events. Daniel/Jesper/Francesco/ runs a combo of TIDDIT + CNVnator, and then genotypes based on a database solution. In this project, we will first focus on the primary workflow. Manta appear to be state-of-the art right now. Noone could provide any relevant benchmark between TIDDIT and Manta at this meeting, so Manta remains the default for now. 

An important note is that within the scope of this project is only to enable filtering between your own cohort and a freq table from the SweRef pop. Utilizing individual SV genotypes from SweRef is out-of-scope for now, and hence the database solution has to be continued to be explored in other projects (eg Nordenskjöld/Lindstrand, SweRef). We will revisit this discussion at the next sprint meeting. 


### Revision of the goals for the next sprint (Next meeting planned for Friday 2016-09-30 at 9.30-11.30, on-site, Uppsala)

Goals

* Finish basic annotation. Annotation will be done at the vcf from each caller separately, and then also run an additional round on the intersected vcf between Manta/Fermi (if that is done).

* Finish implementation of TIDDIT + CNVnator. 

* Test-result presentation: Test current WF on Irma in NGI production environment. (Francesco, sync directly with Johan)
* Benchmarking: Add GenomeSTRIP calls to Palls benchmarking stats. Find out what can be done with the GenomeSTRIP genotyping module. (Pall, sync with Anna/Jin)
* Decision: What caller(s) to run in SweRef SV 1.0. Clear alternatives for how to do genotyping.
