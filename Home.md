Welcome to the RNA_workshop wiki!

### Before the workshop begins, please check out:

[Getting started with UTIA Computing Resources](https://github.com/statonlab/CLI_workshop/wiki/Getting-started-with-UTIA-Computing-Resources)

### Agenda

- [[Day 1]] - Monday, August 14
- [[Day 2]] - Tuesday, August 15
- [[Day 3]] - Wednesday, August 16
- [[Day 4]] - Thursday, August 17
- [[Day 5]] - Friday, August 18

To connect to the Sphinx server (while connected to eduroam wifi or connected to UTK VPN):
```
ssh <your_netid>@sphinx.ag.utk.edu
```

The directory we are using on sphinx:
```
/pickett_shared/teaching/RNASeq_workshop
```

Add this to the end of your .bashrc profile (in home directory):
```
# User specific environment and startup programs

export SPACK_ROOT=/pickett_shared/spack
PATH=$PATH:$HOME/bin:$SPACK_ROOT/bin
. $SPACK_ROOT/share/spack/setup-env.sh
```

## Data used in this course:

[Publication on *Arabidopsis thaliana* strigolactone study](https://onlinelibrary.wiley.com/doi/full/10.1111/ppl.13681)

[Raw read data on NCBI](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA784414)

[Raw read data on ENA](https://www.ebi.ac.uk/ena/browser/view/PRJNA784414)

[Arabidopsis TAIR reference genome and annotation files](https://data.jgi.doe.gov/refine-download/phytozome?organism=Athaliana&_gl=1*6byvx0*_ga*MTQ4NTM4Mzc1LjE2ODY1OTA4NTA.*_ga_YBLMHYR3C2*MTY5MDkxMzcxMS41LjAuMTY5MDkxMzcxMS4wLjAuMA..&expanded=Phytozome-447)

## Other useful info

[[Using tmux to run jobs in the background]]