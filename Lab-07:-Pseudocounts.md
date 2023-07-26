# Pseudocounting with Kallisto

## Kallisto general usage:

```
kallisto index -i <outname>.idx <reference fasta>
kallisto quant -i <transcripts> -b 100 -o $outdir $R1 $R2
```