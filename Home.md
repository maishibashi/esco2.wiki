Welcome to the esco2 wiki!

# mapping and filtering
> fastq files

**maimai@saxophone:~/forMyPaper/fastq_SpikeIn**

## bowtie2_SpikeIn.sh 
* **入力ファイルの指定**                                                                                                                                                   
reads1=($(ls ./${dir}2018_025A2019_003ATT3_Esco2.fastq))　　　<- ここを編集し入力ファイルを指定
* **実行**                                                                                                                                                   
nohup bash bowtie2_SpikeIn.sh > bowtie2_SpikeIn_2018_025A2019_003A.log &　　　　<- 出力先logファイルは対応するrunで作成

> マウス, ヒトにマップされた/されなかったリードのfastqファイル（中間ファイル、通常使わない）

**maimai@saxophone:~/forMyPaper/intermediate**

> マッピング結果（マウスにマップされずヒトにマップされたリードのbamファイル）

**maimai@saxophone:~/forMyPaper/bam_SpikeIn/**

2018_012A_NT0_Esco2-PA_un-mm10-bowtie2-hg19.sort.bam　　　　<- multi hitを含む

2018_012A_NT0_Esco2-PA_un-mm10-bowtie2-hg19.unique.sort.bam　　　　<- unique hitのみ

> マッピングstats結果

**maimai@saxophone:~/forMyPaper/bowtie2_SpikeIn_22018_025A2019_003A.log**                                                                                                                                                   
40993679 (100.00%) were unpaired; of these:　　　　<- # total readsとしてstats表に入力

