Welcome to the Rana-temporaria-genome-assembly wiki! Here you will find all information on the assembly of the European common frog (*Rana temporaria*) genome, produced in Lausanne, Switzerland. 

# Myrtille

This assembly wouldn't be possible if not for our precious "Myrtille" (which translates into Blueberry in English). She was a large mature female who lived a long and happy life in an extremely picturesque pond in the Swiss alps. She selflessly donated her body to science and for that we thank her. Here she is in her alpine home.

[[https://github.com/DanJeffries/Rana-temporaria-genome-assembly/blob/master/figures/IMG_5546.JPG]]
Photo credit: Christophe Dufresnes & Nico Rodrigues


# Assembly

This home page will lead you to the relevant sections of the analyses. Any bespoke scripts used will be available in the `code` directory of this repo. Some analyses can be found in jupyter notebooks which may be too large to view in github. In which case you can view them but pasting the URL for the notebook into [jupyter nbviewer](https://nbviewer.jupyter.org/).

**NOTE**: the paper for this assembly is forthcoming, so we ask that you do not publish anything with this assembly until this paper is out at least on BiorXiv. 

1. [Read and assembly statistics](https://github.com/DanJeffries/Rana-temporaria-genome-assembly/wiki/1.-Reads-and-assembly-stats)
    * Raw read stats
    * Corrected read stats
    * FALCON assembly stats
    * Optical mapping scaffolded assembly stats 
    * BUSCO scores for OM + PB assembly

2. [Read alignment](https://github.com/DanJeffries/Rana-temporaria-genome-assembly/wiki/2.-Read-alignment)
    * Aligning raw reads to assembly
    * Aligning corrected reads to assembly
    * Curating SAM/BAM files


3. [Blobtools](https://github.com/DanJeffries/Rana-temporaria-genome-assembly/wiki/3.-Blobtools)


4. [Identifying heterozygous regions in the assembly]
    * Purging with corrected reads
        * -l5 -m20 -h100
        * -l5 -m20 -h100 Curated genome stats
        * -l5 -m20 -h100 BUSCO

        * -l5 -m25 -h10
        * -l5 -m25 -h10 Curated genome stats
        * -l5 -m25 -h10 BUSCO

        * -l5 -m23 -h100 
        * -l5 -m23 -h100 Curated genome stats
        * -l5 -m23 -h100 BUSCO

5. R. temporaria genome 5. REPEATS
    * Introduction
    * Replong
    * RepeatModeler
    * RED
    * Vsearch

6. Mitochondrion

7. [Linkage map](https://github.com/DanJeffries/Rana-temporaria-genome-assembly/wiki/7.-Linkage-map)

8. R. temporaria genome 8. ANCHORING
* To Do 

9. R. temporaria genome 9. ANNOTATION


10. R. temporaria genome 10. COMPARATIVE GENOMICS
