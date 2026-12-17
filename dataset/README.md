# Local dataset (not tracked by Git)

Download **Common Voice Scripted Speech 27.0 — Urdu** directly from [Mozilla Data Collective](https://mozilladatacollective.com/datasets/cmu5x1w3400cyo107st8cgsoq). The source lists the compressed archive at approximately 5.79 GB. Review the provider's terms before access; do not redistribute the dataset or attempt to identify speakers.

If you already have the dataset, you can keep it in its current local folder or extract/copy it into the following layout:

```text
dataset/
├── README.md
└── cv-corpus-27.0-2026-09-11/
    └── ur/
        ├── validated.tsv
        └── clips/
            ├── common_voice_ur_....mp3
            └── ... 
```

The code uses the validated metadata and the clip files referenced in its path column. The exact extracted folder name may differ; use the actual name on your computer in the notebook's two dataset-path settings.

The repository's .gitignore excludes everything inside dataset/ except this README, as well as audio files, TSV files and archives. Do not force-add raw data to Git.
