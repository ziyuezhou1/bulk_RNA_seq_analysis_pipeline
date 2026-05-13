# Bulk seq splicing Analysis

## Description

FC nuclear bulkseq 数据第一批

Using `sh_RNAseq.sh` as pipeline, `config_RNAseq.ini` as settings

## Prerequisite

建立文件夹

- 20231127_ZT2-22_RNAseq
  
  - src
    
    - sh_RNAseq.sh
    
    - demobatch.sh
  
  - data
    
    - *.fastq.gz files
  
  - config
    
    - config_RNAseq.ini
  
  - output
    
    - tmp

改名：

```bash
在R1、R2前加L0xx（xx为编号）
# 一定要改成.fastq.gz!!!
for f in *.fq.gz
do
    mv "$f" "${f%.fq.gz}.fastq.gz"
done
```

首先激活环境：

```bash
conda activate py38
```

进入`sh_RNAseq.sh`所在目录，提交`demobatch.sh`文件至slurm队列

```bash
#if fastqc needed
export PATH=/share/home/hekwlab/FastQC:$PATH
export PATH=/share/home/hekwlab/RSEM-1.3.3:$PATH
cd ZZY/20231127_ZT2-22_RNAseq/src/
sbatch demobatch.sh

# in demobatch.sh
bash sh_RNAseq.sh /share/home/hekwlab/ZZY/20231127_ZT2-22_RNAseq/data/ \
/share/home/hekwlab/ZZY/20231127_ZT2-22_RNAseq/output/ \
/share/home/hekwlab/ZZY/20231127_ZT2-22_RNAseq/config/config_RNAseq.ini
# 推荐使用绝对路径
# 如果提供了第四个output目录，只会运行secondary analyses（使用已经比对和处理过的文件）
# 因此，如已有比对好的文件，只需后续分析，可再加一个output目录
```

如果要重跑所有分析，记得清空output

至此可完成比对和rsem-generate-matrix

停止后，再激活第二个环境：

```bash
conda deactivate
conda activate py38_2
```

demobatch.sh`中，运行命令后添加output路径（仅运行二级分析）

```bash
bash sh_RNAseq.sh /share/home/hekwlab/ZZY/nucbulkseq_20230217/data/ \
/share/home/hekwlab/ZZY/nucbulkseq_20230217/output/ \
/share/home/hekwlab/ZZY/nucbulkseq_20230217/config/config_RNAseq.ini \
./output20220218/
```

运行`demobatch.sh`

查看splicing结果

查看voila结果，在MAJIQ_文件夹output20230218中，需要激活环境

```bash
conda activate py38
voila view splicegraph.sql ./NS_Control_vs_SD3D_Experiment/NS_Control-SD3D_Experiment.deltapsi.voila
voila view splicegraph.sql ./NS_Control_vs_SD1D_Experiment/NS_Control-SD1D_Experiment.deltapsi.voila
```
