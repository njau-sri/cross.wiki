# Cross

QTL-allele-based GS (Genomic Selection) for optimal cross

He J, Meng S, Zhao T, Xing G, Yang S, Li Y, Guan R, Lu J, Wang Y, Xing Q, Yang B, Gai J (2017) An innovative procedure of genome-wide association analysis fits studies on germplasm population and plant breeding. Theor Appl Genet. doi: [10.1007/s00122-017-2962-9](https://doi.org/10.1007/s00122-017-2962-9)

## Install

Require `C++11` and `Qt4`

Download the source code, and run the `./build.sh <lnx64|win64|win32>`. See the script file for details.

## Usage

There are two executable programs, i.e. `cross-gui` and `cross`.

`cross-gui` is the graphical user interface (GUI).

`cross` is the command-line interface (CLI).

### GUI

Specify input data file and output directory, select options, click `OK` to compute, click `Cancel` to stop computation.

The results will be saved to the specified output directory.

### CLI
```
usage: cross [options]
  --effect  <>              allele effect file
  --map  <>                 linkage map file
  --out  <cross.out>        output file
  --pct  <1,25,50,75,100>   sample percentiles
  --pheno  <>               phenotype file
  --size  <2000>            sample size
  --type  <2>               cross type 2/3/4
  --vcf  <>                 VCF genotype file
```
### Note

If the genetic linkage map is specified and valid, linkage model will be used, otherwise the independant assortment model will be used.

If the phenotype data is specified and valid, the prediction will be adjusted for genetic backgound effect.

## File format

### Genotype data [required]

The genotype data must be a [VCF file](https://vcftools.github.io/specs.html).

### QTL-allele effect [required]

Starts each phenotype by `>TraitName`.

Each row has three columns, QTL-name, QTL-allele, allele effect.

|          |   |   |
|----------|---|---|
| >Trait-1 |   |   |
| Q1       | A | 1 |
| Q1       | C | 2 |
| Q2       | G | 3 |
| Q2       | T | 4 |
| >Trait-2 |   |   |
| Q2       | G | 1 |
| Q2       | T | 2 |

### Genetic linkage map

Each row has three column, marker name, chromosome ID, genetic distance (in cM).

|     |   |   |
|-----|---|---|
| Mk1 | 1 | 0 |
| Mk2 | 1 | 5 |
| Mk3 | 2 | 10 |
| Mk4 | 2 | 20 |

### Phenotype data

| Indiv | Trait-1 | Trait-2 |
|-------|---------|---------|
| N1    | 28.8    | 25.9    |
| N2    | 17.8    | 17.6    |
| N3    | 16.2    | 16.5    |
| N4    | 14.7    | 14.1    |

