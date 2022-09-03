# Download Binaries
## If you are logged in to GitHub
You can download `any` built binary from the [Github Workflow Executions (actions)](https://github.com/ajay-ghub/vati-tools/actions). Click on any of the execution and you will find the corresponding build artifact with name like `vati-tools-executable`

## If you don't have a GitHub Account
You can download the `latest` built artifact from following link here - [vati-tools-executable.zip](https://nightly.link/ajay-ghub/vati-tools/workflows/build-vati-tools/main/vati-tools-executable.zip)

# Running Tool
```
# Unzip the downloaded artifact and go to the directory
% cd vati-tools-executable/bin

# You may have to make the script executable in Unix environment (If you are on Windows, you can skip this step)
chmod +x vati

# Start the Tool Terminal
% ./vati     # For Unix/Mac OS

% .\vati.bat # For Windows

# Now, you can execute available tools, for example:

vati> FILE_CONVERTER -h
Usage: vati FILE_CONVERTER [-hV] [--create-single-file] --input-dir=<inputDir>
                           --input-file-type=<inputFileType>
                           --output-dir=<outputDir>
                           --output-file-type=<outputFileType>
File format converter
      --create-single-file   Create a single (merged) output file
  -h, --help                 Show this help message and exit.
      --input-dir=<inputDir> Directory with input files
      --input-file-type=<inputFileType>
                             Type to convert from
      --output-dir=<outputDir>
                             Directory where output files should be saved
      --output-file-type=<outputFileType>
                             Type to convert to
  -V, --version              Print version information and exit.
  
vati>
```

# Available Tools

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
Categorise IMGT analysis of sequence files based on IG categories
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

# Build Source Code Manually

## Prerequisites

### 1. Apache Maven

This project uses [Apache Maven](https://maven.apache.org/) build tool. You must install it to compile and build the project.

### 2. Java

The source code is written in Java and you will need JDK to compile the code and JRE to execute it.
Minimum supported Java version is **Java-8**.

There different implementation of JDK available, for example [Oracle](https://www.oracle.com/java/technologies/downloads/), [Amazon](https://aws.amazon.com/corretto/), [OpenJDK](https://openjdk.org/) etc. You can install the one you prefer.

After JDK is installed, make sure java command is available on your terminal. 
(You may need to set JAVA_HOME environment variable and add it to your PATH environment variable. You can check your OS specific steps for setting up Java online)

## Build 

```
% cd vati-tools 

% ls
pom.xml src

# From the source directory (where pom.xml file exists), execute following command:
% mvn clean package
...
...

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  4.136 s
[INFO] Finished at: 2022-09-03T13:12:55+05:30
[INFO] ------------------------------------------------------------------------

# After build is successful, you should get a target directory with build artificats
% cd target

% ls
appassembler # This directory will contain the scripts to run the tools
classes
generated-sources
maven-archiver
maven-status
vati-tools-1.0-SNAPSHOT.jar

```

## Run Tool

```
% cd target/appassembler/bin

% ls
vati         # For Unix based system, you will need to execute this script
vati.bat     # For Windows, you will need to execute this script

% ./vati
vati>

# Now, you can execute available tools, for example:

vati> FILE_CONVERTER -h
Usage: vati FILE_CONVERTER [-hV] [--create-single-file] --input-dir=<inputDir>
                           --input-file-type=<inputFileType>
                           --output-dir=<outputDir>
                           --output-file-type=<outputFileType>
File format converter
      --create-single-file   Create a single (merged) output file
  -h, --help                 Show this help message and exit.
      --input-dir=<inputDir> Directory with input files
      --input-file-type=<inputFileType>
                             Type to convert from
      --output-dir=<outputDir>
                             Directory where output files should be saved
      --output-file-type=<outputFileType>
                             Type to convert to
  -V, --version              Print version information and exit.
  
vati>
```
