# Installation -- NCBI

📝   No `_` is allowed in the installation receipt.

```yaml
- species: 'staph_USA300'
  assembly: 'ASM1708v1'
  release: 'GCF-000017085.1'  # <- Change _ to -
  org: 'NCBI'
  LINK_GENOME: 'ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/017/085/GCF_000017085.1_ASM1708v1/GCF_000017085.1_ASM1708v1_genomic.fna.gz'
  LINK_ANNOTATION: 'ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/017/085/GCF_000017085.1_ASM1708v1/GCF_000017085.1_ASM1708v1_genomic.gff.gz'
```