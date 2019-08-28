![GitHub Downloads](https://img.shields.io/static/v1?label=Workshop+9&message=16S+metagenomics&color=blue)

## Introduction

The overall 16S metagenomic analyses is quite fastidious:

![Scheme to sum up the analysis](images/16S-scheme.png)

Check [Galaxy tutorials](https://training.galaxyproject.org/training-material/topics/metagenomics/tutorials/mothur-miseq-sop/tutorial.html) to learn more in detail of how to analyze metagenomics data or the more relaxing [14 parts YouTube](https://www.youtube.com/watch?v=MU8Rn03yNxc) tutorial.


--

![GitHub Downloads](https://img.shields.io/static/v1?label=Lecture+9&message=pdf&color=orange)

--


## In short...

You need [mothur](https://github.com/mothur/mothur), a [local copy](https://www.mothur.org/wiki/Silva_reference_files) of [silva](https://www.arb-silva.de/), have all your files in a folder

```sh
$ ls -al *
input/sampleA_R1.fq.gz
input/sampleA_R2.fq.gz
input/sampleB_R1.fq.gz
input/sampleB_R2.fq.gz
```

and a file with the sample name and file name(s) 

```
sample_1    input/sampleA_R1.fq.gz
sample_99   input/sampleB_R1.fq.gz
```

 or

```
sample_1   input/sampleA_R1.fq.gz  input/sampleA_R2.fq.gz
sample_99  input/sampleB_R1.fq.gz  input/sampleB_R2.fq.gz
```

### Have a try...

```
mkdir 16s/
cd 16s/
cp /media/aquaexcel/16s/*
mothur
```

```sh
make.file(inputdir=., type=fastq, prefix=stability)
make.contigs(file=stability.files, processors=2)
summary.seqs(fasta=stability.trim.contigs.fasta)

screen.seqs(fasta=current, maxambig=0, maxlength=275)
summary.seqs()

unique.seqs();
count.seqs(name=current, group=current);
align.seqs(fasta=current, reference=silva.v4.fasta);
summary.seqs(fasta=stability.trim.contigs.good.unique.align, count=stability.trim.contigs.good.count_table)

screen.seqs(fasta=current, count=current, start=1968, end=11550, maxhomop=8);
filter.seqs(fasta=current, vertical=T, trump=.);
pre.cluster(fasta=current, count=current, diffs=2);
unique.seqs(fasta=current, count=current);
chimera.vsearch(fasta=current, count=current, dereplicate=t);
remove.seqs(fasta=current, accnos=current);
classify.seqs(fasta=current, count=current, reference=silva.pds.fasta, taxonomy=silva.pds.tax, cutoff=80);
remove.lineage(fasta=current, count=current, taxonomy=current, taxon=Chloroplast-Mitochondria-unknown-Archaea-Eukaryota);

dist.seqs(fasta=current, cutoff=0.03);
cluster(column=current, count=current, cutoff=0.03);
make.shared(list=current, count=current, label=0.03);

classify.otu(list=current, count=current, taxonomy=current, label=0.03);
#stability.trim.contigs.good.unique.good.filter.precluster.unique.pick.pick.opti_mcc.0.03.cons.tax.summary
#stability.trim.contigs.good.unique.good.filter.precluster.unique.pick.pick.opti_mcc.0.03.cons.summary

tree.shared()
#stability.trim.contigs.good.unique.good.filter.precluster.unique.pick.pick.opti_mcc.jclass.0.03.tre
#stability.trim.contigs.good.unique.good.filter.precluster.unique.pick.pick.opti_mcc.thetayc.0.03.tre
```

```
mothur_krona_XML.py stability.trim.contigs.good.unique.good.filter.precluster.unique.pick.pick.opti_mcc.0.03.cons.tax.summary > output.xml
ktImportXML output.xml
```