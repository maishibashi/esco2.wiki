Welcome to the esco2 wiki!

# mapping and filtering
> fastq files

**maimai@horn:/work/maimai/forMyPaper**

## bowtie2_SpikeIn.sh 
**maimai@horn:/work/maimai/forMyPaper/bowtie2_SpikeIn.sh**                                                                                                                                                   
このスクリプトは、bowtie2を用いてマウスspike-inゲノム入りのヒトリードをマッピングする。初めにマウスゲノムにリードをマッピングする。続いて、マウスにマップされなかったリードをヒトゲノムにマッピングする（以降の解析に使用する）。並行してマウスにマップされたリードもヒトゲノムにマッピングし、マップされたリード数のみ計算する（spike-inによるリード数補正に用いる）。デフォルトではbam形式で出力されるため、これを一旦sam形式に直し、indexによりuniqueリードだけのファイルも作る。

* **ファイル内を編集、入力ファイルの指定**                                                                                                                                                   
reads1=($(ls ./${dir}2018_025A2019_003ATT3_Esco2.fastq))　　　<- ここを編集し入力ファイルを指定
* **実行**                                                                                                                                                   
nohup bash bowtie2_SpikeIn.sh > bowtie2_SpikeIn_2018_025A2019_003A.log &　　　　<- 出力先logファイルは対応するrunで作成

> マウス, ヒトにマップされた/されなかったリードのfastqファイル（中間ファイル、通常使わない）

**maimai@horn:/work/maimai/forMyPaper/intermediate**

> マッピング結果（マウスにマップされずヒトにマップされたリードのbamファイル）

**maimai@horn:/work/maimai/forMyPaper/bam_SpikeIn/**

2018_012A_NT0_Esco2-PA_un-mm10-bowtie2-hg19.sort.bam　　　　<- multi hitを含む

2018_012A_NT0_Esco2-PA_un-mm10-bowtie2-hg19.unique.sort.bam　　　　<- unique hitのみ

> マッピングstats結果

**maimai@horn:/work/maimai/forMyPaper/bowtie2_SpikeIn_22018_025A2019_003A.log**                                                                                                                                                   
40993679 (100.00%) were unpaired; of these:　　　　<- # total readsとしてstats表に入力

## parse2wig_SpikeIn.sh 
* **スクリプトの複製**                                                                                                                                                   
cp parse2wig_SpikeIn.sh parse2wig_SpikeIn_`2018_025A`.sh　　　<- ここを編集しrun番号で管理
* **ファイル内を編集、入力ファイルの指定**                                                                                                                                                   
reads1=($(ls ./${dir}2018_013B*_un-${build1}-bowtie2-${build2}${uniq}.sort.bam)) 　　　<- ここを編集し入力ファイル（inputリード）を指定
norm_factor1=(35376353 32039162 20000000 44863418 26088276)　　　<- ここを編集しspikein正規化後のリード数を入れる
sample1=(2018_002B_TT0_Mcm7 2018_002B_TT3_Mcm7 2018_002B_TT7_Mcm7 2018_014A_Control_TT0 2018_014A_KD_TT0)　　　<- ここを編集し入力ファイル（ChIPリード）を指定
* **実行**                                                                                                                                                   
nohup bash parse2wig_SpikeIn_`2018_025A`.sh > parse2wig_SpikeIn_`2018_025A`.log &　　　　<- 出力先logファイルは対応するrunで作成

# calculating FE/cFE for 100kb bin
## annotate_100kb.rb
**maimai@horn:/work/maimai/scriptsByMaishiba/annotate_100kb.rb**                                                                                                                                                   
このスクリプトは、除外したい領域のbedファイルおよびdrompaのparse2wigで算出された100 bp bin毎のChIP、inputのリード数ファイルを入力とする。始めに、入力されたbedファイル内の各領域と1 bp 以上被るbinを抽出し、該当bin内のinput、ChIPリード数を0に変換する。その後、100 bp binのinput、ChIPリード数を1,000 binずつ積算することで、100 kbp bin内にマップされるinput、ChIPリードの合計を算出して返す。 

* **実行**                                                                                                                                                   
**maimai@saxophone:/work/maimai/forMyPaper/annotate_100kb.sh**                                                                                                                                                   
**コマンドライン：**                                                                                                                                                   
ruby annotate_100kb.rb <chr> <peaklist> <100b binのIP wigfile> <100b binのinput wigfile> <output_prefix>

