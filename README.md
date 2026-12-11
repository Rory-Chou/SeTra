# Code and Data Attachment for SeTra

This directory contains the supplementary code and data files submitted for anonymous review.

## Contents

```text
code_and_data/
  SeTra_attachment_code.zip
  datasets.zip
  README.md
```

## Code

`SeTra_attachment_code/` provides the public reproducibility-facing part of the project. It is intended to document the experimental interface and support inspection of the data and evaluation protocol during anonymous review.

The complete algorithmic implementation is reserved during anonymous review and will be released in a public repository after acceptance. The current attachment keeps the public interfaces and experimental setup visible while omitting method-specific internals.

## Data

Due to the file-size limitation of the submission system, `datasets.zip` contains only five representative datasets used for reproducing and checking the experimental pipeline.

After unzipping `datasets.zip`, place the extracted `datasets/` directory next to the code directory. The expected layout is:

```text
code_and_data/
  SeTra_attachment_code/
    main.py
    src/
  datasets/
    ALOI.mat
    Caltech101-20.mat
    ProteinFold.mat
    Scene15.mat
    WIKI.mat
  README.md
```

With this layout, named datasets can be loaded directly, for example:

```bash
python main.py --dataset Scene15
```

Alternatively, a `.mat` file can be placed elsewhere and passed explicitly with `--data_path`, for example:

```bash
python main.py --dataset mat --data_path /path/to/Scene15.mat
```

The complete list of datasets, their sources, and citation information are provided in the appendix of the paper. For datasets not included in this zip file, please follow the dataset references in the appendix to obtain the original files.

