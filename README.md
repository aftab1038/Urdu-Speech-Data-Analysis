# Urdu Speech Dataset Analysis

Exploratory data analysis (EDA) of Mozilla Common Voice Urdu scripted speech recordings. This project investigates dataset quality, demographic balance, sentence-length distributions, audio duration and differences across participant groups. It analyzes both text metadata and speech recording duration, providing a practical look at the quality and limitations of a speech dataset for future NLP and automatic speech recognition work.

**Tools:** Python · Pandas · Matplotlib · Seaborn · Librosa · Jupyter Notebook

**Academic work:** Assignment 2, Question 1 — Aftab Nafees (AI-B)

| Recording demographics | Audio duration after filtering |
| :---: | :---: |
| <img src="results/figures/gender-distribution.png" alt="Gender distribution of the cleaned Urdu recordings" width="400"> | <img src="results/figures/filtered-audio-duration-distribution.png" alt="Distribution of audio durations after excluding outliers" width="400"> |

## Key findings

| Metric | Recorded result |
| --- | ---: |
| Original validated recordings | 65,340 |
| Cleaned recordings | 57,928 |
| Columns before / after cleaning | 13 / 10 |
| Recordings with unknown accents | 48,051 |
| Mean sentence length after outlier filtering | 36.58 characters |
| Mean audio duration after outlier filtering | 4.13 seconds |

The figures and metrics are from the original saved notebook results. Counts represent recordings, not necessarily unique speakers.

## Analysis workflow

### 1. Data loading and cleaning

Read the validated.tsv file. Inspect its structure and missing values. Drop three unnecessary metadata columns and records missing age or gender, then fill missing accent information with Unknown. The saved results show 57,928 rows and 10 columns after cleaning, with no remaining missing values in those columns.

### 2. Demographic distribution

Analyze gender, age and accent categories. The cleaned dataset contains 40,435 male recordings and 17,493 female recordings. The twenties age group accounts for 56,363 recordings. Accent information is unknown for 48,051 recordings. This imbalance limits the representativeness of the cleaned dataset.

| Gender | Age |
| :---: | :---: |
| <img src="results/figures/gender-distribution.png" alt="Gender distribution" width="400"> | <img src="results/figures/age-distribution.png" alt="Age group distribution" width="400"> |

### 3. Sentence-length analysis

Compute the number of characters per sentence and examine its distribution. Six extreme values exceeded 200 characters, including a maximum recorded length of 400,810 characters. Excluding those six outliers from the sentence analysis reduced the mean from 49.74 to 36.58 characters and the maximum to 142 characters.

![Distribution of sentence length by age group after filtering](results/figures/sentence-length-violin-plot.png)

### 4. Audio-duration analysis

Use Librosa to get the duration of each referenced audio clip. The saved run recorded durations for all 57,928 cleaned recordings. Seven clips were shorter than 1 second, and 129 were longer than 10 seconds.

After excluding these 136 clips from the audio analysis, 57,792 recordings remained and the mean duration changed from 4.14 to 4.13 seconds.

![Comparison of audio duration distributions before and after outlier filtering](results/figures/audio-duration-before-after-filtering.png)

The sentence and audio outlier filters are separate; they do not produce one shared subset.

### 5. Gender and age comparison

| Gender | Mean sentence length (characters) | Mean filtered audio duration (seconds) |
| --- | ---: | ---: |
| Female | 37.05 | 4.06 |
| Male | 36.38 | 4.16 |

![Sentence length and audio duration group comparisons](results/figures/gender-age-comparison.png)

Only two recordings belong to the sixties age group, so their observed averages cannot support a strong conclusion about older speakers.

## Dataset

**Mozilla Common Voice Scripted Speech 27.0 — Urdu (ur)**

The project uses the Urdu validated metadata and the matching audio clips. The notebook expects a folder named `cv-corpus-27.0-2026-09-11/ur/`.

- [Official dataset page and download](https://mozilladatacollective.com/datasets/cmu5x1w3400cyo107st8cgsoq)
- [Common Voice documentation](https://common-voice.github.io/common-voice-docs/en/datasets/)
- [Local dataset setup instructions](dataset/README.md)

The dataset is intentionally **not included in this repository**. Download it directly from the official provider and follow its terms, including the prohibition on re-hosting the dataset or trying to identify speakers. The project's public-facing notebook retains the original source and aggregate analysis but omits saved raw record previews and unfiltered accent-text listings.

## Repository structure

```text
urdu-speech-data-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── Code.ipynb
├── dataset/
│   └── README.md              # Put your local dataset here; ignored by Git
├── results/
│   ├── README.md
│   ├── figures/               # 14 original analytical plots
│   ├── dataset-summary.csv
│   ├── demographic-counts.csv
│   ├── gender-comparison.csv
│   └── age-comparison.csv
└── docs/
    └── Report.docx
```

## Installation and usage

The original notebook was created on Windows and uses machine-specific absolute dataset paths. Its code is intentionally preserved, including a typo in the first code cell. You need to correct the typo and point the two paths to your own local dataset before re-running it.

### 1. Set up the environment

From the repository root:

```bash
conda create -n urdu-eda python=3.12 pip -y
conda activate urdu-eda
python -m pip install -r requirements.txt
```

Python 3.12 is a suggested environment, not a fully tested set of versions for this specific notebook. The requirements list the imports and notebook frontend required.

### 2. Arrange the existing dataset

Place your own downloaded dataset inside the ignored `dataset/` folder:

```text
dataset/
├── README.md
└── cv-corpus-27.0-2026-09-11/
    └── ur/
        ├── validated.tsv
        └── clips/
            └── *.mp3
```

If your existing dataset is stored somewhere else, there is no need to move it; specify its actual path in the notebook.

### 3. Configure the notebook paths on your computer

Open the notebook using:

```bash
python -m notebook
```

Open `notebooks/Code.ipynb`.

In **Task 1**, replace the original file-loading line (which incorrectly contains `pd nbbbbbbbbb.read_csv`) with a valid pandas call pointing to the dataset. If your Jupyter working directory is the notebook directory, this example uses the repository-relative location:

```python
df = pd.read_csv(
    "../dataset/cv-corpus-27.0-2026-09-11/ur/validated.tsv",
    sep="\t"
)
```

In **Task 4**, update the audio folder path, retaining the trailing slash because the original loop concatenates paths:

```python
audio_folder = "../dataset/cv-corpus-27.0-2026-09-11/ur/clips/"
```

Use an absolute path to the appropriate files if your working directory is different. Do not modify any analysis code. Then run the notebook cells in order. Computing the duration of all clips can take a while.

## Results and report

The following tables are aggregate summaries based on the original saved notebook outputs:

- [Dataset summary](results/dataset-summary.csv)
- [Demographic counts](results/demographic-counts.csv)
- [Gender comparison](results/gender-comparison.csv)
- [Age comparison](results/age-comparison.csv)
- [All original analysis figures](results/figures/)
- [Original assignment report](docs/Report.docx)

## Limitations and verification

- A disproportionate number of recordings represent male speakers and the twenties age group, and many accent values are unknown.
- Missing age/gender records were removed, so selection bias is possible. Counts are recording counts, not unique-speaker counts.
- Clip duration is descriptive metadata, not an assessment of recognition accuracy or audio quality. No speech-recognition model was trained in this analysis.
- The saved notebook results and report were checked for consistency, and the original code and 14 saved charts were reviewed. A fresh complete execution was not performed because the raw dataset is not bundled. The original first-cell syntax error is documented above.

**Author:** Aftab Nafees — Assignment 2, Question 1
