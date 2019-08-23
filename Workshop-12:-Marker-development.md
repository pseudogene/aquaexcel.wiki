![GitHub Downloads](https://img.shields.io/static/v1?label=Workshop+12&message=Markers+development&color=blue)

## Introduction

The overall RAD methodology:

![Scheme to sum up the analysis](images/stacks_full_pipeline.png)
<small>(c) The Stacks pipeline</small>

Check [Stacks manual](http://catchenlab.life.illinois.edu/stacks/manual/) to learn more in detail of how to analyze metagenomics data.

--

![GitHub Downloads](https://img.shields.io/static/v1?label=Lecture+12&message=pdf&color=orange)

--


## Have a try...

```
mkdir -p denovo
denovo_map.pl -M 3 -n 2 -T 2 --samples ./samples --popmap tutorial.pop.txt -o ./denovo
populations -P ./denovo -M tutorial.pop.txt -p 1 -r 0.50 -R 0.50 -t 2 --min_maf 0.01 --write_single_snp --plink --vcf --genepop
```

Check Github [radmap](https://github.com/pseudogene/radmap)

