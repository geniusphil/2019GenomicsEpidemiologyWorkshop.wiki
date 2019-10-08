Ensembl's VEP ([Variant Effect Predictor](https://useast.ensembl.org/info/docs/tools/vep/index.html)) is popular for how it picks a single effect per gene as [detailed here](https://useast.ensembl.org/info/docs/tools/vep/script/vep_other.html#pick), its CLIA-compliant [HGVS variant format](https://varnomen.hgvs.org), and [Sequence Ontology nomenclature](https://useast.ensembl.org/info/genome/variation/prediction/predicted_data.html) for variant effects.

To follow these instructions, we'll assume you have these packaged essentials installed:
```bash
## For Debian/Ubuntu system admins ##
sudo apt-get install -y build-essential git libncurses-dev
sudo apt-get install -y make cmake gcc g++ autoconf
sudo apt-get install -y lftp curl wget bzip2 git unzip pigz
sudo apt-get install -y libncurses-dev zlib1g-dev libbz2-dev liblzma-dev
sudo apt-get install -y libdbi-perl libddb-mysql-perl
sudo apt-get install -y libjson-perl
sudo apt-get indatll -y unzip

## For RHEL/CentOS system admins ##
sudo yum groupinstall -y 'Development Tools'
sudo yum install -y git ncurses-devel
sudo yum -y install perl-DBI

## For PERL package
perl -MCPAN -e 'install Try::Tiny'
perl -MCPAN -e 'install DBD::mysql'
```

VEP has been tested on Perl 5.10 and newer. If you do not have admin rights to upgrade your system Perl, try [Perlbrew](https://perlbrew.pl). I recommend Perl 5.26, if you don't know which one to choose.

Create temporary shell variables pointing to where we'll store VEP and its cache data. The paths below are the default for vcf2maf and maf2maf, but different paths can be used. You'll just need to specify `--vep-path` and `--vep-data` when running vcf2maf or maf2maf:
```bash
# export to .bashrc

export NGS_TOOLS=/home/NGS_tools
export VEP_PATH=/home/NGS_tools/vep
export VEP_DATA=/home/NGS_tools/.vep
export VER=98
```

Download and build `samtools` and `bcftools`, which we'll need for steps below, and when running vcf2maf/maf2maf:
```bash
mkdir $NGS_TOOLS/samtools && cd $NGS_TOOLS/samtools
curl -LOOO https://github.com/samtools/{samtools/releases/download/1.9/samtools-1.9,bcftools/releases/download/1.9/bcftools-1.9,htslib/releases/download/1.9/htslib-1.9}.tar.bz2
cat *tar.bz2 | tar -ijxf -
cd htslib-1.9 && make && make prefix=$NGS_TOOLS/samtools install && cd ..
cd samtools-1.9 && make && make prefix=$NGS_TOOLS/samtools install && cd ..
cd bcftools-1.9 && make && make prefix=$NGS_TOOLS/samtools install && cd ..
rm -rf *.tar.bz2
cd ..
```

Download VEP for release package:
```bash
curl -LO https://github.com/Ensembl/ensembl-vep/archive/release/98.2.zip
tar -zxf 98.2.tar.gz; rm -f 98.2.tar.gz; mv ensembl-vep-release-98.2 $VEP_PATH
cd $VEP_PATH
```

Download VEP for github repository
```bash
git clone https://github.com/Ensembl/ensembl-vep.git
cd ensembl-vep

# Update to newer version
cd ensembl-vep
git pull
git checkout release/$version
perl INSTALL.pl
```

Add that path to `PERL5LIB`, and the htslib subfolder to `PATH` where `tabix` will be installed:
```bash
export PERL5LIB=$VEP_PATH:$PERL5LIB
export PATH=$VEP_PATH/htslib:$PATH
```

Download and unpack VEP's offline cache for GRCh37, GRCh38, and GRCm38:
```bash
# wget
wget -c http://ftp.ensembl.org/pub/release-98/variation/vep/homo_sapiens_vep_98_GRCh37.tar.gz
wget -c http://ftp.ensembl.org/pub/release-98/variation/vep/homo_sapiens_vep_98_GRCh38.tar.gz

# rsync
rsync -zvh rsync://ftp.ensembl.org/ensembl/pub/release-$VER/variation/vep/homo_sapiens_vep_$VER\_GRCh37.tar.gz $VEP_DATA
rsync -zvh rsync://ftp.ensembl.org/ensembl/pub/release-$VER/variation/vep/homo_sapiens_vep_$VER\_GRCh38.tar.gz $VEP_DATA
rsync -zvh rsync://ftp.ensembl.org/ensembl/pub/release-$VER/variation/vep/mus_musculus_vep_$VER\_GRCm38.tar.gz $VEP_DATA
cat $VEP_DATA/*_vep_$VER\_GRC{h37,h38,m38}.tar.gz | tar -izxf - -C $VEP_DATA
```

Install the Ensembl API, the reference FASTAs for GRCh37/GRCh38/GRCm38:
```bash
perl INSTALL.pl --AUTO a --DESTDIR $VEP_PATH --CACHEDIR $VEP_DATA --NO_HTSLIB
perl INSTALL.pl --AUTO afp --SPECIES homo_sapiens --ASSEMBLY GRCh37 --DESTDIR $VEP_PATH --CACHEDIR $VEP_DATA
perl INSTALL.pl --AUTO afp --SPECIES homo_sapiens --ASSEMBLY GRCh38 --DESTDIR $VEP_PATH --CACHEDIR $VEP_DATA
perl INSTALL.pl --AUTO afp --SPECIES mus_musculus --ASSEMBLY GRCm38 --DESTDIR $VEP_PATH --CACHEDIR $VEP_DATA
```

Convert the offline cache for use with tabix, that significantly speeds up the lookup of known variants:
```bash
perl convert_cache.pl --species homo_sapiens --version $VER\_GRCh37 --dir $VEP_DATA
perl convert_cache.pl --species homo_sapiens --version $VER\_GRCh38 --dir $VEP_DATA
perl convert_cache.pl --species mus_musculus --version $VER\_GRCm38 --dir $VEP_DATA
```

VEP Plugins installaton
```bash
# List the available plugins:
perl INSTALL.pl -a p --PLUGINS list

# Download/install all the available plugins:
perl INSTALL.pl -a p --PLUGINS all

# Download/install a defined list of plugins, e.g.:
perl INSTALL.pl -a p --PLUGINS dbNSFP,CADD,G2P
```

Download the `liftOver` binary down the same path, and make it executable:
```bash
wget -c http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/liftOver
chmod a+x liftOver
sudo cp -r liftOver /bin
mv liftOver $NGS_TOOLS/samtools/bin
```

Set `$PATH` to find all those tools, and also add this line to your `~/.bashrc` to make it persistent. Be sure to edit the path below, if you didn't do this in your `$HOME`:
```bash
export PATH=$NGS_TOOLS/samtools/bin:$PATH
```

Download the ExAC r1 VCF with germline variants called across thousands of normal samples excluding TCGA:
```bash
curl -L ftp://ftp.broadinstitute.org:/pub/ExAC_release/release1/subsets/ExAC_nonTCGA.r1.sites.vep.vcf.gz > $VEP_DATA/ExAC_nonTCGA.r1.sites.vep.vcf.gz
```

We'll make some fixes to this VCF, so it's easier to work with:
- Fix the header with a line for AC_Adj0_Filter, so that bcftools won't complain about it
- Remove header lines describing FORMAT, because that data is not in the VCF
- Remove all INFO fields except the allele counts/numbers, to reduce file size
- Remove calls in `known_somatic_sites.bed`, likely somatic events related to clonal hematopoiesis
```bash
echo "##FILTER=<ID=AC_Adj0_Filter,Description=\"Only low quality genotype calls containing alternate alleles are present\">" > header_line.tmp
curl -LO https://raw.githubusercontent.com/mskcc/vcf2maf/v1.6.16/data/known_somatic_sites.bed
bcftools annotate --header-lines header_line.tmp --remove FMT,^INF/AF,INF/AC,INF/AN,INF/AC_Adj,INF/AN_Adj,INF/AC_AFR,INF/AC_AMR,INF/AC_EAS,INF/AC_FIN,INF/AC_NFE,INF/AC_OTH,INF/AC_SAS,INF/AN_AFR,INF/AN_AMR,INF/AN_EAS,INF/AN_FIN,INF/AN_NFE,INF/AN_OTH,INF/AN_SAS $VEP_DATA/ExAC_nonTCGA.r1.sites.vep.vcf.gz | bcftools filter --targets-file ^known_somatic_sites.bed --output-type z --output $VEP_DATA/ExAC_nonTCGA.r1.sites.fixed.vcf.gz
```

Replace the original to save space, and tabix index for efficient lookup by VEP:
```bash
mv -f $VEP_DATA/ExAC_nonTCGA.r1.sites.fixed.vcf.gz $VEP_DATA/ExAC_nonTCGA.r1.sites.vep.vcf.gz
tabix -p vcf $VEP_DATA/ExAC_nonTCGA.r1.sites.vep.vcf.gz
```

Test running VEP in offline mode the provided sample VCFs:
```bash

## GRCh37
./vep --species homo_sapiens --assembly GRCh37 --offline --no_progress --no_stats --sift b --ccds --uniprot --hgvs --symbol --numbers --domains --gene_phenotype --canonical --protein --biotype --uniprot --tsl --pubmed --variant_class --shift_hgvs 1 --check_existing --total_length --allele_number --no_escape --xref_refseq --failed 1 --vcf --minimal --flag_pick_allele --pick_order canonical,tsl,biotype,rank,ccds,length --dir $VEP_DATA --fasta $VEP_DATA/homo_sapiens/$VER\_GRCh37/Homo_sapiens.GRCh37.75.dna.primary_assembly.fa.gz --input_file examples/homo_sapiens_GRCh37.vcf --output_file examples/homo_sapiens_GRCh37.vep.vcf --polyphen b --af --af_1kg --af_esp --regulatory

## GRCh38
./vep --species homo_sapiens --assembly GRCh38 --offline --no_progress --no_stats --sift b --ccds --uniprot --hgvs --symbol --numbers --domains --gene_phenotype --canonical --protein --biotype --uniprot --tsl --pubmed --variant_class --shift_hgvs 1 --check_existing --total_length --allele_number --no_escape --xref_refseq --failed 1 --vcf --minimal --flag_pick_allele --pick_order canonical,tsl,biotype,rank,ccds,length --dir $VEP_DATA --fasta $VEP_DATA/homo_sapiens/$VER\_GRCh38/Homo_sapiens.GRCh38.dna.toplevel.fa.gz --input_file examples/homo_sapiens_GRCh38.vcf --output_file examples/homo_sapiens_GRCh38.vep.vcf --polyphen b --af --af_1kg --af_esp --regulatory

## GRChm38
./vep --species mus_musculus --assembly GRCm38 --offline --no_progress --no_stats --sift b --ccds --uniprot --hgvs --symbol --numbers --domains --gene_phenotype --canonical --protein --biotype --uniprot --tsl --pubmed --variant_class --shift_hgvs 1 --check_existing --total_length --allele_number --no_escape --xref_refseq --failed 1 --vcf --minimal --flag_pick_allele --pick_order canonical,tsl,biotype,rank,ccds,length --dir $VEP_DATA --fasta $VEP_DATA/mus_musculus/$VER\_GRCm38/Mus_musculus.GRCm38.dna.toplevel.fa.gz --input_file examples/mus_musculus_GRCm38.vcf --output_file examples/mus_musculus_GRCm38.vep.vcf --regulatory
```
---
> Fork by https://gist.github.com/ckandoth/5390e3ae4ecf182fa92f6318cfa9fa97