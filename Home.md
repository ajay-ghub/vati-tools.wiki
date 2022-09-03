# Vati Tools

## 1. File Converter

```
File format converter
      --input-dir=<inputDir> Directory with input files
      --input-file-type=<inputFileType>
                             Type to convert from
      --output-dir=<outputDir>
                             Directory where output files should be saved
      --output-file-type=<outputFileType>
                             Type to convert to
      --create-single-file   Create a single (merged) output file [Optional]                             
```

### 1.1. Convert .ab1 files to separate .fasta files

`FILE_CONVERTER --input-dir="<input dir path>" --input-file-type=AB1 --output-dir="<output dir path>" --output-file-type=FASTA`

### 1.2. Convert .ab1 files to single .fasta file

`FILE_CONVERTER --input-dir="<input dir path>" --input-file-type=AB1 --output-dir="<output dir path>" --output-file-type=FASTA --create-single-file`

## 2. Image Processor

```
Image processor to highlight and count high contrast points
      --input-dir=<inputDir>
                  Directory with input files
      --output-dir=<outputDir>
                  Directory where output files should be saved
```

`IMAGE_PROCESSOR --input-dir="<input dir path>" --output-dir="<output dir path>"`

## 3. IMGT Analysis

```
IMGT Analysis of FASTA files
      --input-dir=<inputDir>
                  Directory with input files
      --output-dir=<outputDir>
                  Directory where output files should be saved
      --parallelism=<parallelism> [Optional]
                  Number of tasks to execute in parallel, value should be in
                    range [1, 10]
                  More tasks in parallel would required more network bandwidth
```

### 3.1. Execute IMGT Analysis sequentially

`IMAGE_PROCESSOR --input-dir="<input dir path>" --output-dir="<output dir path>"`

### 3.2. Execute multiple IMGT Analysis in parallel (min 1, max 10)

`IMAGE_PROCESSOR --input-dir="<input dir path>" --output-dir="<output dir path>" --parallelism=5`

## 4. IG Categorisation

```
IMGT Analysis of FASTA files
      --input-dir=<inputDir>
                  Directory with input files (IMGT Analysis Excel files)
      --output-dir=<outputDir>
                  Directory where output files should be saved
      --create-ig-subcategories [Optional]
                  Create IGH, IGK, IGL sub-category files
```

### 4.1. Only create combined excel file

`IG_CATEGORISATION --input-dir="<input dir path>" --output-dir="<output dir path>"`

### 4.2. Also create separate excel file for IGH, IGK and IGL sub-categories

`IG_CATEGORISATION --input-dir="<input dir path>" --output-dir="<output dir path>" --create-ig-subcategories`

## 5. Clustal Alignment

```
Clustal Alignment of AA/NT sequences from IG Categorisation Tool output
      --ig-file=<igFile>   IG Excel file with IGH, IGK and IGL sequence sheets
      --output-dir=<outputDir>
                           Directory where output files should be saved
      --review-pending-jobs
                           Review already submitted jobs instead of submitting
                             new ones
```

### 5.1. Submit new Clustal Alignment jobs

`CLUSTAL_ALIGNMENT --ig-file="<IG file path>" --output-dir="<output dir path>"`

### 5.2. Check status of already submitted jobs and get Clustal Alignment output if completed

`CLUSTAL_ALIGNMENT --ig-file="<IG file path>" --output-dir="<output dir path>" --review-pending-jobs`
